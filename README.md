# NxFn

A [Nanyx](https://github.com/nanyx-lang/nanyx) host for applications made of many functions, each run by a trigger of
its own, in the style of AWS Lambda and Azure Functions. NxFn is a working title.

> **Status: design.** There is no code yet. NxFn needs a compiler feature that isn't built: a host that names its own
> entry-point attributes and takes any number of entry points
> ([nanyx#3687](https://github.com/nanyx-lang/nanyx/issues/3687)).

## What a program looks like

This is proposed syntax. Each function is an ordinary def, marked with what triggers it:

```nanyx
@trigger(Http(method = #get, route = "/orders/{id}"))
def showOrder: [Http] Request -> Response = { request -> ... }

@trigger(Timer(cron = "0 2 * * *"))
def cleanUp: [Clock] Tick -> () = { tick -> ... }

@trigger(Queue(name = "orders", attempts = 3))
def takeOrder: Order -> () = { order -> ... }
```

- A function's type is the one its trigger gives it, checked when the program is compiled. A queue's function takes a
  type of the program's own.
- Functions can be in any module of the application. There is no list to add them to.
- A test calls a function with an event, and needs no host.
- `nanyx build` writes out the triggers, so a platform can set them up without running the program.

## Where the design lives

- **How any host finds and calls entry points** is the compiler's, and is designed in the Nanyx repository, on the
  *Entry points* page of its [Work in progress
  docs](https://github.com/nanyx-lang/nanyx/tree/main/docs/src/content/work-in-progress).
- **What NxFn does with it** belongs here: its triggers, their events, and the platforms it runs on.

In that design NxFn is a package that declares one attribute, `@trigger`. What it takes is a value of any type with an
attached `trigger` function, such as `Timer`, which reads the event and calls the program's function. Adding a trigger
adds a type, and changes nothing in the compiler.

## Still to decide

- **The first triggers.** HTTP and timer are proposed first, since both can be tried with no cloud account, then a
  queue.
- **The first platform**: Azure Functions, AWS Lambda, a server of our own, or a WebAssembly platform such as Spin.
- **Triggers from libraries.** A library can declare a type with a `trigger` as NxFn does. How it reads its event, and
  how a platform learns to raise an event it doesn't know, are open.
- **Failure.** Whether a function can ask for its event to be sent again, or only a crash does that.
- **Outputs.** Whether a function writes to a queue or a store through its return value, as Azure's output bindings do,
  or through a context.
- **Running locally.** What `nanyx run` does with a timer or a queue, and how to fire one function by hand.
- **Settings that differ between deployments**, such as a queue's name in staging.
