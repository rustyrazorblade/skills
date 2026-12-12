# Tokio Actors

With Tokio, the actor is the preferred unit of concurrency.  An actor is a spawned task that owns its state exclusively.  Other code reaches that state only by messages over a channel.

The pattern follows Alice Ryhl's [Actors with Tokio](https://ryhl.io/blog/actors-with-tokio/).  The style guide still applies; this file adds to it.

---

## Prefer an actor to shared locks

- Give mutable state that several tasks use to one actor.  Do not wrap it in `Arc<Mutex<T>>` or `Arc<RwLock<T>>`.
- A `std::sync::Mutex` is acceptable for a short, synchronous critical section that never holds the guard across an `.await`.  A counter or a small map lookup does not need an actor.

## Split the actor from its handle

- An actor has two parts.  The **actor** is a private struct that holds the `Receiver` and the state.  The **handle** is a public `#[derive(Clone)]` struct that holds only the `Sender`.
- The handle hides the fact that an actor exists.  Callers see a normal type with `async` methods.  The message enum, the actor struct, and the channel stay private.
- Name the handle for its domain (`IdAllocator`), not for its mechanism.  Do not put `Actor` or `Handle` in a public name.
- Never merge the actor and the handle into one struct.  If you do, every clone appears to own state that only the task may touch.

## Spawn in the handle's constructor

- The handle's `new` creates the channel, builds the actor, and calls `tokio::spawn`.  Document `# Panics` for a call outside a runtime.
- Give the actor `async fn run(&mut self)`.  Spawn it from the handle with `tokio::spawn(async move { actor.run().await })`.  The `async move` block owns the actor, so `'static` holds, and `run` borrows it from there.
- After `run` returns, the `async move` block still holds the actor.  Put final cleanup there, after the `.await`.
- Never call `tokio::spawn` from inside `run(&mut self)`.  A borrowed `self` cannot move into a `'static` task.

## Messages and replies

- Define one private enum, with one variant per request.
- For a request that needs an answer, put a `respond_to: oneshot::Sender<T>` in the variant.
- In the actor, ignore a failed reply: `let _ = respond_to.send(v);`.  A failed reply means that the caller gave up, for example after a cancel in `select!`.
- In the handle, ignore a failed `send`; the receive fails too.  Map the failed receive to a concrete error, per the style guide's error handling rules.  Do not `expect` a reply in library code.
- For a fire-and-forget message, omit the oneshot.

## Channel bounds are a per-actor decision

Bounded and unbounded channels are both acceptable.  Choose for each actor, and write the reason in a comment where you create the channel.

- **Bounded** (`mpsc::channel(n)`) gives backpressure.  A `send` can wait when the channel is full.
- **Unbounded** (`mpsc::unbounded_channel()`) never waits on `send`.  It also never limits memory.
- Never put bounded channels in a cycle.  Each actor can wait on the next, and the cycle deadlocks.  A oneshot send, an unbounded send, or `try_send` cannot take part in this deadlock.
- To drop work when the consumer cannot keep up, use `try_send` and handle `Full` explicitly.

## Shutdown

- An actor stops when every handle drops: `recv()` returns `None`, and the loop ends.  Do not add a shutdown message unless a caller must wait for a clean stop.
- If handles form a cycle, the last sender never drops.  Break the loop on `None` from the actor's primary channel, or keep the `JoinHandle` and `abort()` it.

## Several channels or several tasks

- An actor that reads more than one channel uses `tokio::select!`.  Give it one `Some(msg) = rx.recv() =>` arm per channel and an `else => break` arm.
- To limit which code can send which messages, give one actor several handle types.
- One handle can front several tasks.  For example, a connection can have a reader task and a writer task that do IO only.

## Keep the run loop responsive

- Do not block inside the message handler.  Move blocking IO or heavy CPU work to `tokio::task::spawn_blocking`, or to a separate actor.
- Instrument the spawned task with a span (`.instrument(span)`) that carries the actor's identity.
- Test through the handle with `#[tokio::test]`.  The handle is the public API, so the test needs no knowledge of the actor.

---

## Example

```rust
use std::fmt;

use tokio::sync::{mpsc, oneshot};

/// The id allocator has stopped and cannot serve the request.
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
pub struct Stopped;

impl fmt::Display for Stopped {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.write_str("id allocator stopped")
    }
}

impl std::error::Error for Stopped {}

enum Message {
    NextId { respond_to: oneshot::Sender<u64> },
}

struct IdAllocatorActor {
    receiver: mpsc::Receiver<Message>,
    next_id: u64,
}

impl IdAllocatorActor {
    fn handle(&mut self, msg: Message) {
        match msg {
            Message::NextId { respond_to } => {
                let id = self.next_id;
                self.next_id += 1;
                // The caller may have given up; that is not an error.
                let _ = respond_to.send(id);
            }
        }
    }

    async fn run(&mut self) {
        while let Some(msg) = self.receiver.recv().await {
            self.handle(msg);
        }
    }
}

/// Hands out unique ids.  Clones share one id sequence.
#[derive(Clone, Debug)]
pub struct IdAllocator {
    sender: mpsc::Sender<Message>,
}

impl IdAllocator {
    /// Starts an allocator whose first id is `first_id`.
    ///
    /// # Panics
    ///
    /// Panics if called outside a Tokio runtime.
    pub fn new(first_id: u64) -> Self {
        // Bounded: each caller awaits its reply, and no cycle exists.
        let (sender, receiver) = mpsc::channel(8);
        let mut actor = IdAllocatorActor { receiver, next_id: first_id };
        tokio::spawn(async move { actor.run().await });
        Self { sender }
    }

    /// Returns the next unique id.
    ///
    /// # Errors
    ///
    /// Returns [`Stopped`] if the allocator has stopped.
    pub async fn next_id(&self) -> Result<u64, Stopped> {
        let (respond_to, response) = oneshot::channel();
        // If the send fails, the receive below fails too.
        let _ = self.sender.send(Message::NextId { respond_to }).await;
        response.await.map_err(|_| Stopped)
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[tokio::test]
    async fn clones_share_one_sequence() {
        let a = IdAllocator::new(7);
        let b = a.clone();
        assert_eq!(a.next_id().await, Ok(7));
        assert_eq!(b.next_id().await, Ok(8));
    }
}
```

---

## Checklist

- [ ] Shared mutable state lives in an actor; a `std::sync::Mutex` guards only a short section with no `.await`.
- [ ] The public type is a `Clone` handle with a domain name; the actor, the message enum, and the channel are private.
- [ ] The handle's `new` spawns `async move { actor.run().await }`; `run` takes `&mut self`.
- [ ] Replies use a oneshot; a stopped actor maps to a concrete error, not a panic.
- [ ] Each channel's bound is chosen per actor, with a comment that gives the reason.
- [ ] No cycle of bounded channels.
