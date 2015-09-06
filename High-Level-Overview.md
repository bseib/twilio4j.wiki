A picture is worth a thousand words. This is how you would express a call flow state machine with twilio4j.

![Overview](http://bseib.github.io/twilio4j/img/TwilioCallFlowStateMachine.png)

The key points are:

* you define your states as an Enum in java.
* you extend the TwilioStateMachineServlet? class.
* in your subclass, write blocks of action code for each enum'd state.
* actions can be TwiML, or Java code.
* where TwiML expects a URL for next action, just pass a enum'd state.
* TwiML is expressed in pure type-safe Java.