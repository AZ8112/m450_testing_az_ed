# Teststrategie

# Exercise 1

## Abstract test cases

| ID  | Input (purchase price P) | Expected discount |
| --- | ------------------------ | ----------------- |
| 1   | P < 15,000               | 0%                |
| 2   | 15,000 <= P <= 20,000    | 5%                |
| 3   | 20,000 < P < 25,000      | 7%                |
| 4   | P >= 25,000              | 8.5%              |

## Concrete test cases

| ID  | Purchase price (CHF) | Expected discount | Expected final price (CHF) | Why this value                                     |
| :-- | :------------------- | :---------------- | :------------------------- | :------------------------------------------------- |
| 1   | 10,000               | 0%                | 10,000.00                  | Normal value (safely inside the 0% range)          |
| 2   | 14,999               | 0%                | 14,999.00                  | Just below the 15,000 lower boundary               |
| 3   | 15,000               | 5%                | 14,250.00                  | Exact lower boundary (15,000)                      |
| 4   | 17,500               | 5%                | 16,625.00                  | Normal value (safely inside the 5% range)          |
| 5   | 20,000               | 5%                | 19,000.00                  | Exact upper boundary ("up to" = inclusive)         |
| 6   | 20,001               | 7%                | 18,600.93                  | Just above the 20,000 boundary                     |
| 7   | 22,500               | 7%                | 20,925.00                  | Normal value (safely inside the 7% range)          |
| 8   | 24,999               | 7%                | 23,249.07                  | Just below the 25,000 upper boundary               |
| 9   | 25,000               | 8.5%              | 22,875.00                  | Exact upper boundary where highest discount starts |
| 10  | 30,000               | 8.5%              | 27,450.00                  | Normal value (safely inside the 8.5% range)        |

---

# Exercise 2 – Car rental website (sixt.ch)

Functional black-box tests: only the website is used, no code.

| ID  | Description                                                            | Expected Result                                                                                                                             | Actual Result                                                                                                                                                                                 | Status | Possible Cause                                                                                                                                                                 |
| :-- | :--------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Open the website (https://www.sixt.ch/)                                | The homepage loads completely and the car search form is shown.                                                                             | The homepage loads completely, no loading delays, and the search form is visible at the top.                                                                                                  | Passed | -                                                                                                                                                                              |
| 2   | Car search: Return date is **before** the pick-up date                 | The search is blocked and a clear error message is shown (e.g., "Return date must be after pick-up date").                                  | The search is automatically replaced with the current date without informing the user.                                                                                                        | Failed | The frontend validation does not catch the error. Instead, the system quietly fixes the input in the background (auto-correction). This can lead to unintended search results. |
| 3   | Only show cars at the selected location                                | The search results only show cars that are available at the chosen pick-up and return location.                                             | After entering the location "Zürich", all listed cars show "Zürich" as the pick-up and return location.                                                                                       | Passed | -                                                                                                                                                                              |
| 4   | Search for a car, select one and add extras (e.g., booster seat)       | The total price is updated correctly and includes the cost of the selected extra.                                                           | After selecting the "child seat" extra (approx. 15 CHF/day), the total price in the summary increases by the correct amount.                                                                  | Passed | -                                                                                                                                                                              |
| 5   | Search for a vehicle at a location with no matching cars (e.g., a van) | The system shows alternative locations where the desired vehicle (e.g., a van) is available, instead of only showing the selected location. | When searching for a van at an unavailable location, a list of locations appears. Locations without availability are marked in red, and locations with availability are in normal black text. | Passed | -                                                                                                                                                                              |

# Teststrategie

# Exercise 1

## Abstract test cases

| ID  | Input (purchase price P) | Expected discount |
| --- | ------------------------ | ----------------- |
| 1   | P < 15,000               | 0%                |
| 2   | 15,000 <= P <= 20,000    | 5%                |
| 3   | 20,000 < P < 25,000      | 7%                |
| 4   | P >= 25,000              | 8.5%              |

## Concrete test cases

| ID  | Purchase price (CHF) | Expected discount | Expected final price (CHF) | Why this value                                     |
| :-- | :------------------- | :---------------- | :------------------------- | :------------------------------------------------- |
| 1   | 10,000               | 0%                | 10,000.00                  | Normal value (safely inside the 0% range)          |
| 2   | 14,999               | 0%                | 14,999.00                  | Just below the 15,000 lower boundary               |
| 3   | 15,000               | 5%                | 14,250.00                  | Exact lower boundary (15,000)                      |
| 4   | 17,500               | 5%                | 16,625.00                  | Normal value (safely inside the 5% range)          |
| 5   | 20,000               | 5%                | 19,000.00                  | Exact upper boundary ("up to" = inclusive)         |
| 6   | 20,001               | 7%                | 18,600.93                  | Just above the 20,000 boundary                     |
| 7   | 22,500               | 7%                | 20,925.00                  | Normal value (safely inside the 7% range)          |
| 8   | 24,999               | 7%                | 23,249.07                  | Just below the 25,000 upper boundary               |
| 9   | 25,000               | 8.5%              | 22,875.00                  | Exact upper boundary where highest discount starts |
| 10  | 30,000               | 8.5%              | 27,450.00                  | Normal value (safely inside the 8.5% range)        |

---

# Exercise 2 – Car rental website (sixt.ch)

Functional black-box tests: only the website is used, no code.

| ID  | Description                                                            | Expected Result                                                                                                                             | Actual Result                                                                                                                                                                                 | Status | Possible Cause                                                                                                                                                                 |
| :-- | :--------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Open the website (https://www.sixt.ch/)                                | The homepage loads completely and the car search form is shown.                                                                             | The homepage loads completely, no loading delays, and the search form is visible at the top.                                                                                                  | Passed | -                                                                                                                                                                              |
| 2   | Car search: Return date is **before** the pick-up date                 | The search is blocked and a clear error message is shown (e.g., "Return date must be after pick-up date").                                  | The search is automatically replaced with the current date without informing the user.                                                                                                        | Failed | The frontend validation does not catch the error. Instead, the system quietly fixes the input in the background (auto-correction). This can lead to unintended search results. |
| 3   | Only show cars at the selected location                                | The search results only show cars that are available at the chosen pick-up and return location.                                             | After entering the location "Zürich", all listed cars show "Zürich" as the pick-up and return location.                                                                                       | Passed | -                                                                                                                                                                              |
| 4   | Search for a car, select one and add extras (e.g., booster seat)       | The total price is updated correctly and includes the cost of the selected extra.                                                           | After selecting the "child seat" extra (approx. 15 CHF/day), the total price in the summary increases by the correct amount.                                                                  | Passed | -                                                                                                                                                                              |
| 5   | Search for a vehicle at a location with no matching cars (e.g., a van) | The system shows alternative locations where the desired vehicle (e.g., a van) is available, instead of only showing the selected location. | When searching for a van at an unavailable location, a list of locations appears. Locations without availability are marked in red, and locations with availability are in normal black text. | Passed | -                                                                                                                                                                              |

---

# Exercise 3 – Bank software (bank-software-mvn)

Console application in Java. On start, 5 accounts are created:

| No. | Name        | Currency | Balance      |
| :-- | :---------- | :------- | :----------- |
| 1   | Rockefeller | USD      | 1,500.00     |
| 2   | Gates       | EUR      | 2,000.00     |
| 3   | Musk        | CHF      | 23,500.00    |
| 4   | Bezos       | EUR      | 100.50       |
| 5   | Branson     | USD      | 1,500,000.00 |

## Black-box test cases

Functional tests as a user: only the console menu is used, no code. Every test starts with a freshly started application.

| ID  | Description                                              | Expected Result                                                | Actual Result                                                                  | Status     | Possible Cause                                                                                         |
| :-- | :------------------------------------------------------- | :------------------------------------------------------------- | :----------------------------------------------------------------------------- | :--------- | :----------------------------------------------------------------------------------------------------- |
| 1   | Main menu: show all accounts (`a`)                       | A list of all 5 accounts is shown.                             | All 5 accounts are listed with number, name and currency.                      | Passed     | -                                                                                                      |
| 2   | Main menu: select existing account (`3`)                 | The details of account 3 are shown and the account menu opens. | "Musk, 23500.00 CHF" is shown, account menu opens.                             | Passed     | -                                                                                                      |
| 3   | Main menu: select non-existing account (`99`)            | A clear error message is shown.                                | "Ein Konto mit dieser Nummer ist nicht vorhanden!"                             | Passed     | -                                                                                                      |
| 4   | Main menu: mixed input (`1a`)                            | An error message is shown.                                     | The menu is shown again without any message.                                   | Failed     | `matcher.find()` finds the digit, then `parseInt` fails and the exception is swallowed without output. |
| 5   | Main menu: invalid word (`abc`)                          | An error message is shown.                                     | The account list is shown (interpreted as `a`).                                | Failed     | Only the first character is checked (`substring(0,1)`), and `find()` is used instead of `matches()`.   |
| 6   | Main menu: empty input                                   | An error message lists the valid options.                      | Error message lists `"u"` instead of `"w"`.                                    | Failed     | Typo in the error message string.                                                                      |
| 7   | Create account (`e`), name "Muster", currency `chf`      | Account 6 is created in CHF with balance 0.00.                 | Account 6, Muster, 0.00 CHF.                                                   | Passed     | -                                                                                                      |
| 8   | Create account with unknown currency (`XYZ`)             | Error message, currency is asked again.                        | Account is created in **USD** (only a hint is shown).                          | Failed     | The `default` branch of the `switch` falls back to USD instead of asking again.                        |
| 9   | Create account with empty name                           | The empty name is rejected.                                    | An account without a name is created.                                          | Failed     | The name input is not validated.                                                                       |
| 10  | Account 1: deposit `5`                                   | Balance is 1,505.00 USD.                                       | Balance is 1,505.00 USD.                                                       | Passed     | -                                                                                                      |
| 11  | Account 1: deposit text (`abc`)                          | Error message, amount is asked again.                          | "Ungültige Eingabe, bitte nochmals!"                                           | Passed     | -                                                                                                      |
| 12  | Account 1: deposit negative amount (`-5000`)             | The amount is rejected.                                        | Balance is **-3,500.00 USD**.                                                  | Failed     | `deposit()` does not check if the amount is > 0.                                                       |
| 13  | Account 1: deposit `NaN` or `Infinity`                   | The amount is rejected.                                        | Balance is **NaN** or **Infinity**.                                            | Failed     | `Double.parseDouble()` accepts these values and nothing checks them.                                   |
| 14  | Account 1: withdraw `500`                                | Balance is 1,000.00 USD.                                       | Balance is 1,000.00 USD.                                                       | Passed     | -                                                                                                      |
| 15  | Account 1: withdraw exactly the balance (`1500`)         | Balance is 0.00 USD.                                           | Balance is 0.00 USD.                                                           | Passed     | -                                                                                                      |
| 16  | Account 1: withdraw just above the balance (`1500.01`)   | Error message "balance too low".                               | "Kontostand zu niedrig (momentan 1500.0 USD)"                                  | Passed     | -                                                                                                      |
| 17  | Account 1: withdraw negative amount (`-100`)             | The amount is rejected.                                        | Balance is **1,600.00 USD** (money is added).                                  | Failed     | `withdraw()` only checks `amount > balance`, not negative amounts.                                     |
| 18  | Account 4: withdraw too much (`999`), then try to cancel | User can cancel the action.                                    | Endless loop until a valid amount (e.g., `0`) is entered.                      | Failed     | The input loop has no exit option.                                                                     |
| 19  | Account menu: empty input                                | Error message is shown.                                        | **Crash** with `StringIndexOutOfBoundsException`.                              | Failed     | `substring(0,1)` is called on an empty string.                                                         |
| 20  | Transfer 100 from account 1 (USD) to 5 (USD)             | 1: 1,400.00 USD, 5: 1,500,100.00 USD                           | 1: 1,400.00 USD, 5: 1,500,100.00 USD                                           | Passed     | -                                                                                                      |
| 21  | Transfer 100 from account 1 (USD) to 3 (CHF)             | Account 3 receives the converted amount.                       | Account 3 receives 111.00 CHF (fixed rate 1.11).                               | Passed     | -                                                                                                      |
| 22  | Transfer 100 from account 2 (EUR) to 3 (CHF)             | Account 3 receives the converted amount.                       | "Es wurde keine Umrechnung vorgenommen", 100 is added 1:1.                     | Failed     | `convertCurrency()` only covers USD→CHF, USD→EUR and CHF→USD.                                          |
| 23  | Transfer to the own account                              | Error message is shown.                                        | "Bitte ein anderes Konto als das momentane Konto auswählen!"                   | Passed     | -                                                                                                      |
| 24  | Transfer to non-existing account (`99`)                  | Error message is shown.                                        | "Ein Konto mit dieser Nummer ist nicht vorhanden!"                             | Passed     | -                                                                                                      |
| 25  | Transfer negative amount (`-1000`) from account 1 to 5   | The amount is rejected.                                        | 1: **2,500.00**, 5: **1,499,000.00** (money is taken from the target account). | Failed     | No check for negative amounts in `transferAmount()`.                                                   |
| 26  | Delete account 4 (`l`, `j`), then select `4` again       | Account is deleted and can no longer be selected.              | "Konto mit Nummer 4 wurde gelöscht", then "nicht vorhanden".                   | Passed     | -                                                                                                      |
| 27  | Delete account, cancel with `n`                          | "Action cancelled" is shown.                                   | "Aktion abgebrochen."                                                          | Passed     | -                                                                                                      |
| 28  | Delete account, empty confirmation                       | Error message or ask again.                                    | **Crash** with `StringIndexOutOfBoundsException`.                              | Failed     | Same `substring(0,1)` problem in `getConfirmation()`.                                                  |
| 29  | Account menu: switch account (`w`)                       | Back to the main menu.                                         | Main menu is shown.                                                            | Passed     | -                                                                                                      |
| 30  | Quit (`q`)                                               | "Auf Wiedersehen!" and the app ends.                           | "Auf Wiedersehen!" and the app ends.                                           | Passed     | -                                                                                                      |
| 31  | Exchange rate (`w`), input `CHF USD`                     | The current rate is shown (e.g., "1 CHF = 1.1 USD").           | -                                                                              | Not tested | Needs internet and a valid API key.                                                                    |
| 32  | Exchange rate with unknown currency (`GBP USD`)          | Error message, input is asked again.                           | "Ungültige Eingabe oder unbekannte Währung !"                                  | Passed     | -                                                                                                      |
| 33  | Exchange rate with `CHF\|USD`                            | Error message (separator not allowed).                         | The input is accepted.                                                         | Failed     | Regex `[ \|,\|>]` is a character class, so `\|` counts as a valid separator.                           |
| 34  | Exchange rate with invalid API key / limit reached       | A clear error message is shown.                                | -                                                                              | Not tested | Based on the code: the result is 0.0 and then nothing is printed at all.                               |

## White-box: suitable methods

| ID  | Class                | Method                   | Why suitable                                    | What to test                                                    |
| :-- | :------------------- | :----------------------- | :---------------------------------------------- | :-------------------------------------------------------------- |
| 1   | `Account`            | `deposit(double)`        | Pure logic, no input/output                     | Positive, 0, negative, `NaN`, `Infinity`                        |
| 2   | `Account`            | `withdraw(double)`       | Two branches (`amount > balance`)               | Below, equal and above the balance, negative                    |
| 3   | `Account`            | Constructor / `getId()`  | Static `counter` for IDs                        | IDs are unique and increase by 1                                |
| 4   | `Bank`               | `createAccount(...)`     | Creates the account **and** adds it to the list | Return value, `getNumberOfAccounts()` +1                        |
| 5   | `Bank`               | `getAccount(int)`        | Loop with two exits                             | Existing ID, missing ID (`null`), empty list                    |
| 6   | `Bank`               | `deleteAccount(Account)` | Changes the list                                | Account is gone, count -1, deleting an unknown account          |
| 7   | `Counter`            | `convertCurrency(...)`   | 4 paths with fixed rates                        | Each path once, including the 1:1 fallback                      |
| 8   | `Counter`            | `transferAmount(...)`    | Balance check + conversion                      | Success, balance too low, different currencies, negative amount |
| 9   | `Counter`            | `getConfirmation()`      | `substring(0,1)` without length check           | `j`, `n`, `J`, empty                                            |
| 10  | `ExchangeRateOkhttp` | `getExchangeRate(...)`   | External call with error branch                 | With a mock server: valid JSON, error JSON, timeout             |

## White-box: concrete test cases

| ID  | Method call                         | Precondition       | Expected result                  | Why this value                                                      |
| :-- | :---------------------------------- | :----------------- | :------------------------------- | :------------------------------------------------------------------ |
| 1   | `withdraw(50)`                      | Balance 100        | `true`, balance 50               | Normal value (else branch)                                          |
| 2   | `withdraw(100)`                     | Balance 100        | `true`, balance 0                | Exact boundary (amount = balance)                                   |
| 3   | `withdraw(100.01)`                  | Balance 100        | `false`, balance 100             | Just above the boundary (if branch)                                 |
| 4   | `withdraw(-50)`                     | Balance 100        | `false`                          | Negative value, should be rejected (currently fails)                |
| 5   | `deposit(0.1)` + `deposit(0.2)`     | Balance 0          | `getBalance() == 0.3`            | Shows the `double` rounding problem (currently 0.30000000000000004) |
| 6   | `getAccount(2)`                     | Accounts 1–3 exist | Account 2                        | Match inside the loop                                               |
| 7   | `getAccount(99)`                    | Accounts 1–3 exist | `null`                           | Loop ends without a match                                           |
| 8   | `deleteAccount(acc2)`               | Accounts 1–3 exist | `getAccount(2) == null`, count 2 | Account is really removed                                           |
| 9   | `convertCurrency(100, USD, CHF)`    | -                  | 111.0                            | Path 1                                                              |
| 10  | `convertCurrency(100, USD, EUR)`    | -                  | 91.0                             | Path 2                                                              |
| 11  | `convertCurrency(100, CHF, USD)`    | -                  | 90.0                             | Path 3                                                              |
| 12  | `convertCurrency(100, EUR, CHF)`    | -                  | Not 100                          | Fallback path, should convert (currently fails)                     |
| 13  | `getConfirmation()` with input `""` | -                  | `false`, no exception            | Empty input (currently crashes)                                     |

Note: `convertCurrency()` and `getConfirmation()` are `private` and read directly from `System.in`. To unit-test them, they need to be package-private or moved into their own class, and the `Scanner` should be passed in through the constructor.

## Improvements / best practices

| ID  | Problem                                                                                                                                   | Improvement                                                                                        |
| :-- | :---------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------- |
| 1   | Money is stored as `double` → rounding errors                                                                                             | Use `BigDecimal` or store cents/Rappen as `long`                                                   |
| 2   | `Account` does not validate amounts                                                                                                       | `deposit()` / `withdraw()` throw an `IllegalArgumentException` for amounts <= 0, `NaN`, `Infinity` |
| 3   | `Counter` mixes input, output and business logic                                                                                          | Move logic (transfer, conversion) into service classes, `Counter` only handles input/output        |
| 4   | `Scanner(System.in)` is hard-coded                                                                                                        | Pass the `Scanner` in through the constructor (dependency injection) → testable                    |
| 5   | API key is in the source code (and in Git)                                                                                                | Read it from an environment variable or config file, and rotate the key                            |
| 6   | `catch (Exception e)` with `instanceof` checks                                                                                            | Catch specific exceptions (`NumberFormatException`, `AccountException`)                            |
| 7   | `substring(0,1)` without length check, `find()` instead of `matches()`                                                                    | Check `isBlank()`, use `trim()` and `matcher.matches()`                                            |
| 8   | Fixed and incomplete exchange rates, while a live API exists                                                                              | One central `CurrencyConverter` class that covers all pairs (or uses the API)                      |
| 9   | OkHttp `Response` is never closed, HTTP status is not checked                                                                             | `try (Response r = ...)` and `if (!r.isSuccessful())`                                              |
| 10  | Dead code: `InputMismatchException` can never happen with `nextLine()`, `pseudoDeleteAccount()` is unused, `throws IOException` in `main` | Remove it                                                                                          |
| 11  | Typo `AccountExeption`, inner non-static class                                                                                            | Rename to `AccountException` and make it its own top-level class                                   |
| 12  | Account IDs come from a static `counter` in `Account`                                                                                     | Let `Bank` assign the IDs                                                                          |
| 13  | Manual loop in `getAccount()` (there is even a TODO for it)                                                                               | `accounts.stream().filter(...).findFirst()` returning `Optional<Account>`                          |
| 14  | Amounts are sometimes formatted (`%.2f`), sometimes not (`1500.0`)                                                                        | Use the same format everywhere                                                                     |
| 15  | Outdated dependencies: Gson 2.8.2 (known vulnerability CVE-2022-25647), OkHttp `5.0.0-alpha.11`                                           | Update to current stable versions, use LTS Java (21) instead of Java 20                            |
| 16  | No tests at all                                                                                                                           | Add JUnit 5 to `pom.xml`, tests in `src/test/java`, OkHttp `MockWebServer` for the API             |
| 17  | Mixed languages (English comments, German output)                                                                                         | Code in English, UI texts in one consistent language                                               |
