# How did we ensure that our code was reliable and accurate?

[Click here to view all user stories and their respective acceptance tests ](https://tree.taiga.io/project/mikevogt-mikevogtvarimamodel/wiki/acceptance-tests)

* To ensure that our code was both reliable and accurate we made use of Travis CI.
* Travis CI is a hosted continuous integration service that is used to build and test software projects hosted at GitHub. Travis CI was instrumental in ensuring our code produced accurate and reliable outputs as it would track precisely the coverage of our code. 
* In addition to Travis we created numerous unit tests which which would check that the calculations produced the correct values.
* The unit tests were conducted by feeding test data to a unit test program that we coded, the data would then be manipulated to produce the required output. If this output was the correct output then it would pass our unit test otherwise it would fail. The unit tests allowed us to see which parts of our program were not working properly and thus guided us in resolving it.
* These unit tests were coded in python as we wanted to keep the language consistent with what we had been using.
* Examples of our unit tests can be seen under the code tab on our Github page.