# CONTRACTS

1. Native contract : ERC-20 Standard
2. Client contract : CLI-01 Standard
3. Controller contract : CON-01 Standard

## ERC-20 STANDARDS

1. _`approve()`_

   ```
   function approve(address spender, uint256 amount) public virtual override returns (bool)
   ```

   _approves to allow desired contract to spend a desired amount of tokens._

2. _`decreaseAllowance()`_

   ```
   function decreaseAllowance(address spender, uint256 subtractedValue) public virtual returns (bool)
   ```

   _decrease the allowance allowed to a contract._

3. _`increaseAllowance()`_

   ```
   function increaseAllowance(address spender, uint256 addedValue) public virtual returns (bool)
   ```

   _increase the allowance allowed to a contract._

4. _`mint()`_

   ```
   function mint(address _to,uint256 _amount)external override onlyClient
   ```

   _mint new tokens of desire amount to desired address._

   > Client only can access this function.

5. _`renounceownership()`_

   ```
   function renounceOwnership() public virtual onlyOwner
   ```

   _Ownership is assigned to address(0)_

   > Owner only can access this function.

6. _`setClient()`_

   ```
   function setClient(IClient _client)public onlyOwner
   ```

   _change Client contract address to desired address._

   > Owner only can access this function.

7. _`transfer()`_

   ```
   function transfer(address recipient, uint256 amount) external returns (bool)
   ```

   _transfer your desired amount of tokens to the desired address._

8. _`transferFrom()`_

   ```
   function transferFrom(
        address sender,
        address recipient,
        uint256 amount)
        public virtual override returns (bool)
   ```

   _transfer function to transfer tokens from `from` to `to`.

   > allowance should be checked before using this function.

9. _`transferOwnership()`_

   ```
   function transferOwnership(address newOwner) public virtual onlyOwner
   ```

   _transfer Ownership to `newOwner`_

   > Can be called only by Owner

10. _`_beforBet()`_
  
    ```
    function _beforeBet(address _from,uint256 _amount) external view override returns(bool result)
    ```
    
    _validate before placing Bet_

11.  _`allowance()`_

     ```
     function allowance(address owner, address spender) public view virtual override returns (uint256)
     ```

     _allowance returns the allowed amount to a specified spender_

12.  _`balanceOf()`_

     ```
     function balanceOf(address account) public view virtual override returns (uint256)
     ```

     _returns the balance of a specified

13.  _`Client()`_

     _returns current Client contract address_

14.  _`decimals()`_

     _returns decimals of ERC20_

15.  _`name()`_

     _returns name of the ERC20_

16.  _`owner()`_

     _returns owner of the ERC20_

17.  _`symbol()`_

     _returns symbol of the ERC20_

18.  _`totalSupply()`_

     _returns totalSupply()_

## CLI-01 STANDARDS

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

## CON-01 STANDARDS

1. _`changeUserStatus()`_

   ```
   function changeUserStatus(address _user,bool _approved)public onlyGuard
   ```
   _change the user allowance in the contract_

   _if true : approvedUser_
   _if false: unapprovedUser_

   >Used only by Guard 

2. _`createRound()`_
   ```
   function createRound()public onlyOperator returns(uint256 roundId)
   ```
   _calls the createRound function in the client contract_

   _Operator only can access the function._

   _`Operator` is a external address that makes calls based on blocks._

   >only operator can use this function
 
3.  _`distributeDailyRewards()`_

    ```
    function distributeDailyReward()external onlyOperator
    ```
    _disturbutes dailyrewards to all the approved users_

   >only operator can use this function.

4.  _`editLevel()`_
    ```
    function editLevel(uint256 _level,uint256 _condition)public onlyGuard returns(string memory message)
    ```

    _edits level requirements for desired level_
    
    >only guard can access this function.

5.  _`finishRound()`_

    ```
    function finishRound(uint256 _choice) 
    ```

6.  _`renounceOwnership()`_
    
    ```
    function renounceGuardship() public virtual onlyGuard
    ```
    _allocates the guardship to address(0)_
   
    >OnlyGuard can use this function

7. _`setBSCV()`_
   
   ```
   function setBSCV(IBSCV _token)public onlyGuard
   ```
   _change BSCV to desired contract_
   
   >Only guard can use this function

8. _'setClient()`

   ```
   function setClient(IClient _client)public onlyOperator
   ```

   _change Client contract to desired contract

   >Only operator can use this funtion.

9. _`setCountdown()`_
  
   ```
   function setCountDown(uint32 _countDown)public onlyGuard
   ```

   _change countdown blocks between the rounds_

   >Only guard can use this function.

10. _`setOperator()`_

    ```
    function setOperator(address _operator)public onlyGuard
    ```

    _change operator to desired operator_
   
    >Only operator can use this function.

11. _`transferGuardship()`_

    ```
    function transferGuardship(address newGuard) public virtual onlyGuard 
    ``` 
    _transfers guardship to new Guard_

    >Only guard can access the function.

12. _`withdrawRevenue()`_

    ```
    function withdrawRevenue(address _withdraw)public onlyGuard
    ```
   
    _withdraws all BSCV token under the controller_

    >onlyGuard can access this function.

13. _`dailyRewardInterval()`_
   
    _returns the blocks between each daily reward session_

14. _`distributeDailyRewards()`_
  
    ```
    function distributeDailyReward()external onlyOperator
    ``` 

    _distributes daily rewards to the approved user_

    >Only operator can used this function.

15. _`getCurrentRoundId()`_

    ```
    function getCurrentRoundId()external view override returns(uint256)
    ```

    _returns the current round id_

16. _`guard()`_
    
    _returns the current guard address_

17. _`levelrequirements`_

    ```
    function levelRequirements(uint256 _level,uint256 _betCounts)external view override returns(bool _result)
    ```
   
    _returns bool for level Upgradation_

18. _`nextDailyRewardAt()`_ 

    _returns the nextDailyreward block_

19. _`Round()`_
 
    _returns current roundID_

