*     don't remove all that code, you are fucking up the fork
*     fix test is always good
*     1 branch with no merges and loads of commits, me like
*     application runs, all tests run and do not fail
*     if i add my tests (they use the original gilded rose public method as is, i need to refactor all my tests --> this means your refactor broke the application that uses the gilded rose. --> huge regression tests needed.
*     conjured items are incorrect, they should degrade twice as fast. The rest of the tests are ok, this is also not ok in your functional overview. This is a plus because the product owner could read this at the beginning of your refactor and could notify you.
*     I don't see the tests before you start refactoring how did you manage the regression?
*     why use test orders?
*     clean tests, level equal to main code = good
*     who is responsible for what?, how many classes do you need to change to add the conjured item? I have name handling, but also in the legendary items there is a part that takes care of the names, i have a handler that will do all the calculations for all items. All of the responsibilities are over multiple classes. see https://www.tripled.io/25/08/2016/The-anemic-domain-model/
*     I only see 1 interface for the type what is logical as you are using a factory but the naming, handling, exception management are hard liked to that item making for a fragile system.
*     it is easy to read what 1 item does and how, very clean


