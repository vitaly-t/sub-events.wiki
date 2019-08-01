Other libraries may offer separate interfaces for emitting and consuming events, arguing for safety. This library, however, keeps it simple - one class for emitting and consuming events.

The author believes that in most cases, the suggested safety is in fact a useless overhead, as you can control what is happening within your application.

The only example where protecting events may be useful is when creating a reusable library/package that exposes events. For such a case you can encapsulate event types, like in the example below.


