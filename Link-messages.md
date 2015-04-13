#LinkMessages

| Name                    | num     | str                                                                              | id              | description                                                           |
| ----------------------- | ------- | -------------------------------------------------------------------------------- | --------------- | --------------------------------------------------------------------- |
| `XCITE_ADD_AROUSAL`     | -8041   | `AvatarUuid or targetSeat,arousalIncrement,maxArousal,textToSpeak,kink`          | -               | adding Arousal to someone      |
| `XCITE_CLEAR_RULES`     | -8043   | -                                                                                | -               | clears the complete ruleset    |
| `XCITE_ADD_RULE`        | -8044   | `targetSeat,rule,arousalIncrementPerMinute,maxArousal,kink[#targetSeat,rule...]` | -               | adds a new rule to the ruleset |

#Parameters

| Name                        | type      | description                                                           |
| --------------------------- | --------- | --------------------------------------------------------------------- |
| `AvatarUuid`                | `key`     | |
| `targetSeat`                | `integer` | |
| `rule`                      | `string`  | see below |
| `arousalIncrement`          | `integer` | `-10`?` - 10` (Xcite specification)|
| `arousalIncrementPerMinute` | `float`   | If your arousalIncrementPerMinute is less than ~3.0, the Xcite cooldown may trigger between your increments|
| `maxArousal`                | `integer` | `0-100`, Xcite! will always cut the current Arousal to this value, so be careful if you want to use values other than 100. Also keep in mind, that more than one rule may match. |
| `textToSpeak`               | `string`  | you must not use the following signs: `, | # ^ §` |

#Rule syntax

`!` can be referred to as logical `NOT`<br/>
`~` can be referred to as logical `AND`

`[[!]seatnumber[~[!]seatnumber]....]`

EACH matching rule will get applied (logical `OR`)

#Example NC content
```
LINKMSG|-8043
LINKMSG|-8044|1,!2,3,99,bondage
LINKMSG|-8044|1,2,15,100,sting#2,1,5,100,sadism

ANIM|whatever
SATMSG|-8041|%AVKEY%,5,99,Welcome on board!
NOTSATMSG|-8041|%AVKEY%,-5,99,Bye bye.

ANIM|whatever
```