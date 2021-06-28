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



