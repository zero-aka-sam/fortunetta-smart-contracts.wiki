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
   function increaseAllowance(address spender, uint256 addedValue) public virtual returns (bool)**
   ```
   _increase the allowance allowed to a contract._

4. _`mint()`_
   ```
   function mint(address _to,uint256 _amount)external override onlyClient**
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
   >Can be called only by Owner 

10. _`_beforBet()`_
   ```
   function _beforeBet(address _from,uint256 _amount) external view override returns(bool result)
   ```
   _validate before placing Bet_
11. _`allowance()`_
    ```
    function allowance(address owner, address spender) public view virtual override returns (uint256) 
    ```
   _allowance returns the allowed amount to a specified spender_
12. _`balanceOf()`_
    ```
    function balanceOf(address account) public view virtual override returns (uint256)
    ```
    _returns the balance of a specified address_
13. _`Client()`_
    _returns current Client contract address_
14. _`decimals()`
    _returns decimals of ERC20_
15. _`name()`
    _returns name of the ERC20_
16. _`owner()`
    _returns owner of the ERC20_
17. _`symbol()`
    _returns symbol of the ERC20_
18. _`totalSupply()`
    _returns totalSupply()_

## CLI-01 STANDARDS

1.  `initiateRound()`

_starts the round, with new block timer_

1.  `betOnOne()`

_places bet on option one_

2.  `betOnTwo()`

_places bet on option two_

3.  `betOnThree()`

_places bet on option three_

4.  `retrieveDailyRewards() `

_retrieves the reward information set with allocateDailyRewards() method_

> **OUTPUT SAMPLE**

```

[
{
day : 1,
amount : 500
},
{
day : 2,
amount : 400
}
]

```

4.  `receiveDailyReward( day : Int, address : address )`

_distributes allocated amount, received as response invoking retrieveDailyRewards() _

> **VALIDATIONS**

-   The method privately calls, validateDailyRewardsElibility(), and distributes reward only if eligibility is true.

5.  `validateDailyRewardsEligibility(day : Int, address : address)`

_validates if, eligible for the respective daily reward_

> **OUTPUT SAMPLE**

```
true || false
```

6.  `validateUnlockLevelEligibility(currentLevel : Int, address : address)`

_validates if, eligible for the next level to be unlocked_

**OUTPUT SAMPLE**

```
true || false
```

6.  `unlockLevel([{currentLevel : Int, address : address })`

_unlocks the next level and awards respective badges_

## CON-01 STANDARDS

1.  `initiateRound()`

_starts the round, with new block timer_

2.  `declareOneAsWon()`

_declares option one as won, and distributes the winning funds_

3.  `declareTwoAsWon()`

_declares option two as won, and distributes the winning funds_

4.  `declareTwoAsWon()`

_declares option three as won, and distributes the winning funds_

5.  `allocateDailyRewardsAndEligibility([{day : Int, level : Int, reward : Int, minBets : Int, minSpend : Int, minAge : Int ]},...)`

_allocates reward amounts and eligibilities to receive respective daily rewards_

> **NOTE**

-   Min age is the timeframe spent after the first bet.

6. `allocateLevelsAndEligibility([{level : Int, title : String, minBets : Int, minSpend : Int, minAge : Int ]})`

_allocates eligibilities to receive respective level batches_

> **NOTE**

-   Min age is the timeframe spent after the first bet.

7. `setBetFee(percent : Int)`

_sets percentage fee on bet transactions_
