Tests
-------
You can implement two types of tests for an actor in the leapp-repository:
- Functional tests
     - These tests provide fabricated input messages for the actor, check the output messages and check for side effects stated in the actor's description.
     - These tests should consider the actor to be a black box, so ideally they should written by somebody who doesn't know the code.
- Unit tests
     - These tests deal with individual actor's functions/methods.
     - You can't unit test any method/function within the actor.py. You can write unit tests only for the functions/methods within actor's libraries.
     - Thus, to be able to write unit tests for an actor, ideally the only thing in the actor.py's _process()_ method is calling the entry-point function of the actor's library python module.
Both types of tests need to reside in the actor's _tests_ folder.