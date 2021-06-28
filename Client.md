## Client inherits _IClient_ , _Ownable_

_Client contract is a user interface where the user can do the following_
* can bet
* can withdraw thier pendingRewards
* can query current round information
* can query users information


## Data Types:
In client contract there are several number of mapping,structs and some state variables.
### `mapping:`


`UserId:` 
  ```
   mapping(address => uint32)private userId;
  ```
  _each address is mapped to each uint32 which the userId for the address_

  _userId is based on the length of the users array_


`betAmounts:`

  ```
  mapping(address => mapping(uint256 => uint256))private betAmounts
  ```
  _each address is mapped to uint256 which represents round id and the last uint256 represents the betAmount in the current round_

  _this is majorly used to prevent the user from entering same round more than once_

### Structs:
`Round`
   ```
   struct round{
        uint256 roundId;
        uint32 start;
        uint32 end;
        address[] bettingAddressesOnOne;
        uint256[] bettingAmountsOnOne;
        address[] bettingAddressesOnTwo;
        uint256[] bettingAmountsOnTwo;
        address[] bettingAddressesOnThree;
        uint256[] bettingAmountsOnThree;
        uint256 winningChoice;
        uint256 totalPrize;
     }
   ```

_has all information about round_

`User`
   ```
  struct User{
        uint32 UserID;
        uint32 Level;
        uint256 PendingRewards;
        uint256 CollectedRewards;
        uint256 LockTill;
        uint256 BetCounts;
        bool Approved;
    }
   ```

_has all information about users_
***


### Arrays:
`rounds`
```
round[] internal rounds
``` 
_array of struct round_

`users`
```
User[] internal users;
```

_array of struct users_

***


### State Variables:
`BSCV`

```
IBSCV public BSCV;
```

`Controller`

```
IController public Controller;
```

`countdown`

```
uint32 public Countdown;
```

`Tax`

```
uint256 public Tax = uint256(10);
```

`restTime`

```
uint256 public restTime;
```


***

### Events:
`betPlaced`

```
event betPlaced(uint32 userID,uint256 choice,uint256 _amount);
```

_emits when someone places bet_

`roundCreated`

```
event roundCreated(uint256 roundId);
```

### Constructor:
```
  constructor(IBSCV _token,IController _controller,uint32 _countdown,uint256 _restTime){
        BSCV = _token;
        Controller = _controller;
        Countdown = _countdown;
        restTime = _restTime;
    }
```
***
### Functions:

1. _`addRewards()`_

   ```
   function addRewards(uint256 _userId,uint256 _amounts) external override onlyController
   ```

   _add specified amount of Reward to the specified userId._

   >Controller only can access this function


3. _`approveUser()`_

   ```
   function approveUser(uint32 _userId)external override onlyController
   ```

   _approve user allows the controller to allow the desired user id to place bet and receive daily rewards_

   >Controller only can access this function

3. _`bet()`_

   ```
   function bet(uint256 _choice,uint256 _amount)public returns(uint32 _userID,uint256 amount,string memory result)
   ```

   _allows the users to bet on current round._
   

   _If the user is new , an userId is assigned to the address and the userId is used to reterieve information about the User_


4. _`betManager()`_
   
   ```
   function betManager(uint32 _userId,uint256 _choice,uint256 _betAmount)public Approved Free returns(uint256)
   ```

   _betManager can be directly called without authorization & level checking which consumes much gas._


   _Drawback of using this function is the level wont upgraded.To upgrade bet from the normal bet function_

5. _`collectRewards()`_
   
   ```
   function collectRewards()public Approved
   ```

   _allows to withdraw pending rewards under their userId_

   >only Approved are allowed to use this function.

6. _`createRound()`_
   
   ```
   function createRound() external override onlyController returns(uint256)
   ```

   _only controller could create the round_

   >only Controller is allowed to use this function

7. _`renounceOwnership`_

   ```
   function renounceOwnership() public virtual onlyOwner
   ```

   _renounce this contract ownership to address(0)

   >only Owner is allowed to use this function

8. _`setBSCV`_
   
   ```
   function setBSCV(IBSCV _token)public onlyOwner
   ```

   _Change the BSCV token to desired ERC20_

   >only Owner is allowed to use this function

9. _`setController`_
   
   ```
   function setController(IController _controller) public onlyOwner
   ```

   _Change controller to new controller contract_

   >only Owner is allowed to use this function

10. _`setRestime()`_
   
    ```
    function setRestTime(uint256 _rest)public onlyOwner
    ```

    _change the rest time given each time after a bet_

    >only owner is allowed to use this function

11. _`setWinningChoice()`_
    
    ```
    function setWinningChoice(uint256 _choice) external override onlyController
    ```

    _set the current Round winning choice._

    >only controller is allowed to access this function

12. _`transferOwnership()`_
    
     ```
     function transferOwnership(address newOwner) public virtual onlyOwner
     ```
   
     _transfer ownership to desired address_

     >only owner is allowed to access this function

13. _`unapprovedUser()`_
    
     ```
     function unapproveUser(uint32 _userId)external override onlyController
     ```

     _unapprove an existing user where the exisiting user cant place bet,receive daily rewards_

     >only owner is allowed to access this function

14. _`BSCV()`_

     _returns ERC20 address_

15. _`Controller`_
   
    _returns Controller address_

16. _`Countdown()`_
    
    _returns countdown blocks between each round_

17. _`currentInfo()`_

    ```
    function currentInfo() external view override returns(
      address[]memory,      // addresses bet on choice 1
      uint256[]memory,      // amounts bet on choice 1 by the addresses on 1st array 
      address[]memory,      // addresses bet on choice 2
      uint256[]memory,      // amounts bet on choice 2 by the addresses on 3rd array
      address[]memory,      // addresses bet on choice 3
      uint256[]memory,      // amounts bet on choice 3 by the addresses on 5th array
      uint256)              // totalPrize
    ```
   
    _returns current round betting information_

18. _`getPendingRewards()`_
    
    ```
    function getPendingRewards(address _user)public view Approved returns(uint256)
    ```
    _returns pending rewards of a user address

    >only approved users can access this function.

19. _`getRoundInfo()`_

    ```
    function getRoundInfo(uint256 _roundId)public view returns( uint256 roundId,
        uint256 start,                             //start block of the round
        uint256 end,                               //end block of the round
        address[] memory bettingAddressesOnOne,    //choice 1 addresses
        uint256[] memory bettingAmountsOnOne,      //amounts of choice 1 address
        address[] memory bettingAddressesOnTwo,    //choice 2 addresses
        uint256[] memory bettingAmountsOnTwo,      //amounts of choice 2 address
        address[] memory bettingAddressesOnThree,  //choice 3 addresses
        uint256[] memory bettingAmountsOnThree,    //amounts of choice 3 address
        uint256 winningChoice,                     //winner of the round
        uint256 totalPrize)                        //totalPrize of the round
    ```

    _returns information of a desired round_  

20. _`getUserID()`_
    
    ```
    function getUserId(address _address)external view override returns(uint32)
    ```

    _returns userId of a desired address

21. _`getUserinfo()`_

    ```
    function getUserInfo(uint32 _userId)external override view returns(uint32 UserID,
       uint32 Level,                             //level of a user
       uint256 PendingRewards,                   //pendingRewards
       uint256 CollectedRewards,                 //collected rewards
       uint256 LockTill,                         //rest time till the mentioned block
       uint256 BetCounts,                        //total betcounts from this userid
       bool Approve)                             //true : approved user // false: unapproved user
    ```

    _returns the user inforamtion by userId_

22. _`owner()`_
    
    _returns the owner address.

23. _`restTime()`_

    _returns the rest time used after a bet to lock the user for some blocks._

24. _`Tax()`_
    
    _returns the tax charged in each bet._

25. _`totalUsers()`_

    _returns the length of the userId array which represents the totalusers_

26. _`setTax()`_
   
    ```
    function setTax(uint256 _number)public onlyOwner
    ```

    _changes the tax percentage_



