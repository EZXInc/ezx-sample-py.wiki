# 📨 Message Handlers

Message handlers in `ezx-pyapi` define how incoming messages from the iServer are processed. All messages are decoded to Python objects (subclasses of `EzxMsg`) and passed to the handler for business logic execution.

---

## 🧱 Default Handler: `empty_msg_handler`

The default handler logs all incoming messages, except for heartbeats, which are logged at the debug level.

```python
from iserver.net import empty_msg_handler

def empty_msg_handler(msg_subtype: int, msg: EzxMsg):
    if msg_subtype == IserverMsgSubType.HEARTBEAT.value:
        logger.debug(f"received heartbeat message={msg_subtype}, msg={msg}")
    else:
        logger.info(f"received msg={msg}")
```

---

## 🧩 Setting Your Own Custom Handler

You can pass a custom handler when creating the `ApiClient`:

```python
client = ApiClient(connection_info, msg_handler=my_handler)
```

Or assign it afterward:

```python
client._msg_handler = my_handler
```

The handler function must accept two arguments:

```python
def my_handler(msg_subtype: int, msg: EzxMsg):
    # process the message
```

---

## 💼 Sample Use Case

A typical message handler updates order caches and positions:

```python
def msg_handler(msg_subtype, msg):
    if msg.myID in pending_orders:
        pending_orders.pop(msg.myID)

    if msg_subtype == IserverMsgSubType.ORDERRESPONSE.value:
        process_order_update(msg)
    elif msg_subtype == IserverMsgSubType.REJECT.value:
        process_reject(msg)
```

In `process_order_update`, you can update positions or remove canceled orders:

```python
def process_order_update(msg: OrderResponse):
    if msg.event == Events.EXEC.value:
        update_fill(msg)

    if util.is_closed(msg):
        open_orders.pop(msg.routerOrderID, None)
    else:
        open_orders[msg.routerOrderID] = msg
```

---

## 🧠 Notes

- All message objects passed to your handler are subclasses of `EzxMsg`
- Heartbeats are decoded as `HeartBeatMsg` but usually filtered out
- It’s safe to mutate application state inside your handler, but **always wrap in try/except** to prevent unhandled exceptions from crashing the receive thread

---

For more advanced patterns (e.g. dispatching by subtype), see the `api_functions.py` file in the sample app.
