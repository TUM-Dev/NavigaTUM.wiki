# Floor Numbering Systems

Even though it may seem trivial at first, the numbering of floors is not for all buildings straight forward. In order to treat the differences correctly, we document all the specifics of some buildings that we know.

For reference, we define the default systems as 0 for the main entrance and the floor number the difference in floors to the main entrance. If there is no specific main entrance we consider the floor with the majority of entrances, not counting obvious small side entrances. Intermediate floors (Zwischengeschoss) might be called as such, but are numbered like a regular floor.

## Variations

### Shift by one
The main entrance / ground floor uses the number 1.

**Buildings:** None so far (?)

### Shift by more than one
The lowest relevant floor / basement uses the number 1. Usually this means a shift by two.

**Buildings:** Chemie (shift 2), Physik (shift 2)

### Intermediate floor
There is an intermediate floor that seems like a regular floor except that it is usually smaller and it is not counted as a floor (i.e. above it is floor 1, below floor 0)

**Buildings:** 0101, 0509, studitum-garching, ...

# Room Numbering Systems

There are two room numbering systems used at TUM: The SAP-ID (Roomcode) and the building-specific number (Arch-ID). This refers mainly to the Arch-ID, which has a lot more variation unlike the Roomcode. But for completeness, the roomcode is given as:

`1234.EG.567`

where `1234` is the 4-digit building ID, `EG` (or `01`, `U1`, `Z1`, `DG` etc.) the floor, and `456` the 3-digit room number. The room number may be followed by a suffix letter (e.g. `567A`). Usually there is a correspondence between the room number and the Arch-ID (e.g. `xxxx.01.567M` <-> `1567m`).

## 3-Digit Systems
### <1:floor><2:room number>
This system is exactly equal to the `<1:floor><3:room number>` system, except that the room number has only 3 digits.

Buildings: Mensa Arcisstr. (0206), S4

Variations:
* A variation of this system uses a `.` between the floor and room number (e.g. StudiTUM Innenstadt (S1)).
* For S2 the floor -1 uses `-10xx` instead of `-1xx` (at least in our data?).
* For S3 the floor -1 uses `Uxx` instead of `-1xx`.
* For 2920 (Gabelsbergerstr. 47) the floor -1 uses `-0xx` instead of `-1xx`.

## 4-Digit Systems
### <1:floor><3:room number>
The most common 4-digit room numbering system is composed of the floor as the first digit, followed by 3 digits of the room number. If the floor is below the ground, a `-` is prefixed (e.g. `-1xxx` for U1).

* This system is being used for most buildings at the Stammgelände (Nordgelände, Zentralgelände and some buildings, e.g. S5 at the Südgelände).
  * Zentralgelände: The first digit of the room number indicates the building (`x5xx` -> Z5, `x0xx` -> Z10). The intermediate floor between 0 and 1 is denoted by a `Z` (`Zxxx`). In some cases there is a suffix (e.g. `xxxxA`).
  * Nordgelände: All room numbers are prefixed by `N` to differentiate them from the Zentralgelände. For intermediate floors (ZG) the suffix `ZG` is used. In case there is a suffix for the room number (`A`) and intermediate floor, the final Arch-ID will look like `NxxxxAZG`. 
  * Südgelände: There is (according to our data) no prefix, but only S5 uses this numbering system. S5 however repeats the floor in the first digit of the room number (e.g. `00xx` or `33xx`), leading to clashes with the Zentralgelände (e.g. `2207`). For the basement, the system changes to a 1-or-2-digit system with the prefix `K` (e.g. `K2` or `K12`).
  * Südostgelände (only 0305): Room numbers are prefixed by `S` and the room number starts with a `5` (e.g. `S-1568A` for a basement floor)