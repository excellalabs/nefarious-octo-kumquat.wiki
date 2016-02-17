RubyConf 2015 - How to Stop Hating Your Test Suite - Favorites

I had the opportunity to attend RubyConf this year with several of the develpers from my team. It got off to a fantastic start as the first talk I attended was How to Stop Hating Your Test Suite by Justin Searls over at TestDouble. It easily was my favorite talk of the conference. This is a brief overview of some of my favorite points:


## Why the hate

Many projects go through a similar life cycle:

- Start off in experimentation mode. Things are fun, flexible and teams are able to pivot easily
- Eventually we get to the point where we've worried about breaking things so we turn to writing a test suite
- If we write tests in a haphazard and unorganized way they tend to be slow, convoluted and every time we want to change something we spend inordinate amounts of time updating tests
- Eventually teams reach the point where they are wishing they could go back to the beginning when were able to change stuff and move quickly

## Prevention is key
- Structure – physicality of our tests, what tests look like
- Isolation – how we isolate test indicates value
- Feedback – do our test make us productive

## Structure
### Too big to fail

Big objects are harder to deal with...why?

|Big Objects have:                       |Then tests require:      |
|----------------------------------------|-------------------------|
|Many dependencies                       |Lots of test setup       |
|Multiple side effects and return values |Numerous verifications   |
|Many logical branches                   |**Many test cases to write** |
