### already checked
* 1\. ok
* 2\. ok
* 3\. ok
* 4\. ok + ok linear breakage probability
* 5\. ok
* 6\. ok
* 7\. ok 
* 8\. ok
* 10\. ok
* device history is implemented
* mocking + junit tests

### pluses
* \+ agile development
* \+ JSON config file
* \+ streams
* \+ generics + Kotlin super-fancy generics
* \+ threads 
* \+ concurrent access, mutability/immutability
* \+ lambdas

### design patterns in the project:
* singleton
* consumer producer
* observer observable
* lazy loading
* double dispatch
* builder pattern
* static factory
* chain of responsibility
* state machine

**+ 5 - i time**

### TODO:
* ~rozsekat builder~ -> please see `HouseBuilder` now it is possible to build it using config build or custom build
* ~custom hlasky kdyz se nepodari build~ -> please see `ConfigLoader`, wrong JSON will result in returning `null` + logging that error, and because it is our beloved Kotlin, you have check that whether it is `null` or not. 
* ~9. dokumentace k zarizenim - udelat lazy z json configu~ -> please see `DataApi.documentation`