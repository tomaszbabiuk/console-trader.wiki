Here are the guidelines on how to contribute to console-trader project:

### Adding a new task
 In this project we use package-per-feature concept, so if you want to create a brand new task, please create a new package for it

How to implement new task:
1. Create new class that extends ```Task``` class
2. Implement ``` match(paramsRaw: String)```. In this function you need to check if given parameter (e.g ```watchrsiabove(XRP/USD|70)``` is matching to your task. If you return true then this task will be launch with given parameters
3. Implement ```execute(paramsRaw: String)```. In this function you need to perform all of your business logic. If you need to parse parameters please create class that extends ```ExtendedParams``` class and use ```splitParameters(params: String)``` method. For presenting results you can use ```ResultPresenter``` interface.
4. Open ```main.kt``` file
5. Put your class object into ```actions``` or ```tasks``` array or both of it
6. Add your task description into ```printUsage()``` method