Testing is located in the `CWToolsTest` project and uses the [Expecto](https://github.com/haf/expecto) library. Tests are run by running the project with `dotnet run`; the default with no args is to run all tests.

The bulk of the testing is integration testing, running a full instance of the validation against a test folder and checking that errors are only raised on expected lines. [/testfiles/configtests/rulestest](https://github.com/tboby/cwtools/tree/master/CWToolsTests/testfiles/configtests/rulestests) contains the majority of these tests.

The test runner searches for folders, so simply adding a new folder to `rulestests` will add it to the test suite.

## Rules test structure

A test folder such as [STL/values](https://github.com/tboby/cwtools/tree/master/CWToolsTests/testfiles/configtests/rulestests/STL/values) consists of two parts:
### Rules.cwt

A `rules.cwt` file containing all the rules setup for these tests. These are in the format that is used for the final application. A snippet:

```
types = {
    type[event] = {
        path = "game/events"
...
}
alias[effect:date] = date_field
alias[effect:datetime] = datetime_field
```

### Test files

These files are organised in folder as if this were a real mod. So for the above rules, it will validate the files in the `events` folder. These are treated as real script files and validated using the rules above. The single [test.txt](https://github.com/tboby/cwtools/blob/master/CWToolsTests/testfiles/configtests/rulestests/STL/values/events/test.txt) file in this test contains a series of statements testing that simple values are validated correctly.

For the above snippet from the rules, the relevant lines are:
```
        #error
        date = 10
        #error
        date = 1000.13.30
        #error
        date = 1000.12.35
        date = 1000.12.30

        #error
        datetime = 10
        #error
        datetime = 1000.13.30
        #error
        datetime = 1000.12.35
        datetime = 1000.12.30
        #error
        datetime = 1000.12.30.50
        datetime = 1000.12.30.15
``` 

The test runner expects a single error per line marked with `#error`, and no errors anywhere else.