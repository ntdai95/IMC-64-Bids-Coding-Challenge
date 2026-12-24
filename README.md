# IMC 64 Bids Coding Challenge

My Java solutions to the first round of IMC's 64 Bids coding challenge in 2021. I reached the final round and placed in the top 250 of 1,500 participants.

Each problem lives in `round1/<Problem>/src/<Problem>.java` as a single class with the method the challenge called. The IntelliJ project files are kept beside each one.

## FastRead

The input is a market data message in JSON: a timestamp, a book name, and lists of bids and asks, each with a price and a volume. The goal is to read as little of the message as possible, so the method returns skip (`S`) and read (`R`) instructions instead of parsing the whole string. It skips the field names, reads only the values, and stops once a bid is at or above the minimum sell price or an ask is at or below the maximum buy price. At that point a trade is possible and the rest of the message no longer matters.

With this 159 character message:

```json
{"timestamp":1632400000,"book":"ABC","bids":[{"price":10.5,"volume":3},{"price":10.2,"volume":7}],"asks":[{"price":11.0,"volume":2},{"price":11.4,"volume":5}]}
```

| Max buy | Min sell | Characters covered | Why it stops there |
| --- | --- | --- | --- |
| 9.0 | 12.0 | 158 of 159 | No price crosses either limit, so every value is read |
| 9.0 | 10.4 | 59 of 159 | The first bid, 10.5, already clears the sell limit |
| 11.0 | 12.0 | 120 of 159 | The first ask, 11.0, is within the buy limit |

The second case returns `S13 R11 S8 R4 S9 R1 S8 R5` and never looks at the second bid or any ask.

## FlatCallsAndPuts

Given calls and puts, each with a strike price and a volume, the method picks a set of calls and a set of puts with the same total volume, so the position is flat, and returns the largest amount by which the puts' strike value exceeds the calls'. When there is more than one put, it tries every subset on both sides. That is a brute force search, so it only suits short lists. With a single put, it looks for one call of the same volume.

For calls of 100 x 1, 105 x 2 and 110 x 1 against puts of 120 x 2 and 115 x 2, it returns 50: all four call units cost 420 and all four put units are worth 470.

## TimeValue

Converts a time to expiry given in days, hours and minutes into years, using a 365 day year, and rejects values out of range. 36 days and 12 hours gives 0.1.

## PointGroups

Returns a fixed sequence, 1 up to 500 and back down to 1, repeated twice. It does not read its two input lists.

## Running a solution

None of the classes has a `main` method, since the challenge called each method directly. The quickest way to try one is `jshell`, which ships with JDK 9 and later:

```
cd round1/TimeValue/src
jshell TimeValue.java
jshell> new TimeValue().calculateTime(36, 12, 0)
$2 ==> 0.1
```
