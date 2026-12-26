# webworker.generated.d.ts Diffs

```diff
Index: webworker.generated.d.ts
===================================================================
--- webworker.generated.d.ts
+++ webworker.generated.d.ts
@@ -4071,9 +4071,9 @@
    * The **`error`** read-only property of the ErrorEvent interface returns a JavaScript value, such as an Error or DOMException, representing the error associated with this event.
    *
    * [MDN Reference](https://developer.mozilla.org/docs/Web/API/ErrorEvent/error)
    */
-  readonly error: any;
+  readonly error: unknown;
   /**
    * The **`filename`** read-only property of the ErrorEvent interface returns a string containing the name of the script file in which the error occurred.
    *
    * [MDN Reference](https://developer.mozilla.org/docs/Web/API/ErrorEvent/filename)

```
