## Introduction

This guide gives a general overview of Peribot's internals, and what Peribot
does to handle each message it receives. For a more comprehensive look at this
subject, take a look at the [full documentation] for Peribot.

## The Processor Concept

In general, Peribot composes a series of **processors** to handle messages.
Within Peribot's internal world, a processor is simply any Ruby object that
responds to a `call` method taking three things:

  * A `Peribot::Bot` (i.e. a Peribot instance) as the first positional argument
  * A message (in the standard [[Message Format]]) as the second positional
    argument
  * A block, taking a single argument, to which every resulting message is
    yielded (we'll call it the "acceptor")

The higher-level processing classes in Peribot (`Peribot::Processor` and
`Peribot::Service`) each implement a `call` method that invokes them in the
necessary manner to execute their respective functionalities. Hypothetically,
even a simple `Proc` meeting these requirements could be used within any stage
of Peribot's pipeline in place of a full-blown class.

The following points should be understood about processors:

  * The `call` method should generally return to its caller as quickly as
    possible. A typical implementation will simply schedule the entirety of its
    processing work on a background thread. (Note that Peribot does this
    internally using `Concurrent::Future` from the [concurrent-ruby] library.)
  * The return value of the `call` method is undefined, for the sake of
    implementation flexibility.
  * The `call` method could potentially throw an exception, and callers should
    consider this case. However, if any error handling is necessary it will
    generally need to happen within the processor itself. Peribot is not
    designed for use cases where error handling strategies other than writing
    to stderr and dropping messages are a critical requirement.

[concurrent-ruby]: http://concurrent-ruby.com

Naturally (as they are essentially just functions), processors are ephemeral,
and are spawned each time a new message is processed. Shared state is made
available through the Peribot instance given to each processor when it is
called. Because Peribot is designed to operate in a multithreaded environment,
this makes it easier to write safe processing logic (as Peribot aims to provide
thread-safety within all of the functionality exposed by the instance).

### Processor Chains and Groups

Peribot composes individual processors using processor chains and processor
groups, each of which is itself implemented as a processor.

**Processor chains** run sub-processors serially to provide for use cases like
filtering and transformation of messages. Every message output by a
sub-processor in a chain causes a copy of the next processor in the chain to be
spawned. This continues until the end of the chain is reached. When there are
no processors in the chain, messages are simply forwarded directly to the
acceptor.

**Processor groups** run sub-processors in parallel, fanning messages out to
multiple independent sub-processors. Each sub-processor receives the group's
acceptor as its own acceptor when called. When there are no processors in the
group, messages are simply dropped.

## Processing Stages

Peribot implements five stages of message processing:

  * The **filter** stage, which accepts or drops incoming messages (without
    modifying them)
  * The **preprocessor** stage, where all incoming messages can be transformed
    for downstream consumers if needed
  * The **service** stage, where multiple services act on a message and
    potentially create replies as a result
  * The **postprocessor** stage, where all outgoing messages from all services
    can be transformed or filtered
  * The **sender** stage, which sends replies back to the messaging platforms
    from which they came

The filter, preprocessor, and postprocessor stages are each implemented using a
processor chain, while the service and sender stages are each implemented using
a processor group. The overall pipeline is a processor chain.

A message received by a Peribot instance runs through each of the five chains
in the order given above. Individual processors queue up their work on
background threads, asynchronously handle the message, and send their replies
off to other processors.

### Using the Processors

Every Peribot instance provides a **registry** for each processing stage, which
can be referenced using an accessor method on the bot matching the name of the
stage. Individual processors register themselves with the bot using these
registries (generally by implementing a `register_into` method that gets called
by the bot instance's `use` method). For example, a service is registered by
calling `bot.service.register MyService`. An array of registered processors can
be obtained using the registry's `list` method.

When the `accept` method of a Peribot instance is called, Peribot uses these
registries to obtain lists of the processors that will handle the message.
Then, it simply sends the message off.

The `accept` method supports an optional `stage:` keyword argument, which can
be used to bypass parts of the overall pipeline and send a message directly
into a given stage. This could be useful, for example, if a preprocessor needs
to send a reply to a message. Although such functionality can be useful in
certain cases (e.g. to implement a "welcome" system for your bot), it should be
used carefully.

## Next Steps

* Read [[Building Services]] to learn about Peribot's major higher-level
  abstraction for message processing.
* Take a look at the [full documentation] for the framework.
* Return to the [[Home]] page for a full listing of the wiki's contents.

[full documentation]: http://www.rubydoc.info/github/ahamlinman/peribot/master
