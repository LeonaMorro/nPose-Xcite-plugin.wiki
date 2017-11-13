#LinkMessages

| Name                    | num     | str          | id  | description                                                           |
| ----------------------- | ------- | ------------ | --- | --------------------------------------------------------------------- |
| `XCITE_COMMAND`         | `-8040` | `cmd,params` | -   | |

#XCITE_COMMAND

| cmd          | params                                                                               | description                           |
| ------------ | ------------------------------------------------------------------------------------ | ------------------------------------- |
| (ONLY V0.1)`showMenu`   | `target,basePath[,localPath]`                                                        | shows a (very simple) menu            |
| `addArousal` | `target,arousalIncrement,maxArousal[,textToSpeak[,kink]]`                            | adding Arousal to someone             |
| `tiltCock`   | `target,tiltFlag[,tiltDegree]`                                                       | foces or restore a tilt (may or may not work, I never tested it) |
| `clearRules` | -                                                                                    | clears the complete ruleset           |
| `addRules`   | `seatNumber/rule/arousalIncrementPerMinute[/maxArousal[/kink]][,SeatNumber/rule...]` | adds one or more rules to the ruleset |

#Parameters

| Name                        | type      | description                                                           |
| --------------------------- | --------- | --------------------------------------------------------------------- |
| (ONLY V0.1)`target`                    | `mixed`   | AvatarUuid or %AVKEY%<sup>[1]</sup> or seatNumber |
| (ONLY V0.1)`targetSeat`                | `integer` | seatNumber |
| (ONLY V0.1)`basePath`                  | `string`  | %CARDNAME% or the menuPath were the Xcite! menu should be located (important for the Back button). Example: "Main:Utilities:Xcite!"
| (ONLY V0.1)`localPath`                 | `string`  | for internal use, usualy you don't need this |
| `rule`                      | `string`  | see below |
| `arousalIncrement`          | `integer` | `-10`?` - 10` (Xcite specification)|
| `arousalIncrementPerMinute` | `float`   | If your arousalIncrementPerMinute is less than ~3.0, the Xcite cooldown may trigger between your increments|
| `maxArousal`                | `integer` | `0-100`, Xcite! will always cut the current Arousal to this value, so be careful if you want to use values other than 100. Also keep in mind, that more than one rule may match and that the Avatar may be influenced in another way. |
| `textToSpeak`               | `string`  | you must not use the following signs: `, | / ^ §` |
| `tiltFlag`                  | `integer` | `1`: forces a tilt, `0`: restore the tilt (may or may not work, I never tested it) |
| `tiltDegree`                | ?         | TODO: I simply don't know it currently (may or may not work, I never tested it) |

[1]: `%AVKEY%` can only be used in a `LINKMSG/SATMSG/NOTSATMSG`<br/>

#Rule syntax

`!` can be referred to as logical `NOT`<br/>
`&` can be referred to as logical `AND`

`[[!]seatnumber[&[!]seatnumber]....]`

EACH matching rule will get applied (logical `OR`)

#Example NC content
```
LINKMSG|-8040|clearRules
LINKMSG|-8040|addRules,1/!2/3/99/bondage
LINKMSG|-8040|addRules,1/2/15/100/sting,2/1/5/100/sadism

ANIM|whatever
SATMSG|-8040|addArousal,%AVKEY%,5,99,Welcome on board!
NOTSATMSG|-8041|addArousal,%AVKEY%,-5,99,Bye bye.

ANIM|whatever
```