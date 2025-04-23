# 🐞 Debugging Tips

This page includes basic guidance for debugging issues when working with the `ezx-pyapi` library.

---

## 📋 Enable Logging

The API uses the built-in Python `logging` module for runtime diagnostics. By default, messages are logged to standard output.

If you're not seeing logs or want to increase verbosity, adjust the logging configuration in your application or set a custom logging level:

```python
import logging

logging.basicConfig(level=logging.DEBUG)
```

For more information on Python logging, see the [official logging documentation](https://docs.python.org/3/library/logging.html).

---

## 🔍 Common Issues

### ❌ Can't Connect to iServer
- Double-check the `host` and `port` in your `ConnectionInfo`
- Ensure your local network allows outbound TCP connections to the iServer

### 🔑 Logon Fails
- Make sure `company`, `user`, and `password` are correct
- Confirm that the `logonType` value is appropriate for your use case

### 🤖 No Messages Received
- Verify you're using a valid `msg_handler` function
- Add logging or print statements to confirm if the handler is being called

---

## 🧪 Live Debugging

Use the interactive shell (e.g., `interactive.py`) to quickly connect and send test messages.

```python
from interactive import *
connect()
status()
```

---

Let us know if you’d like to contribute additional troubleshooting tips based on your experience.
