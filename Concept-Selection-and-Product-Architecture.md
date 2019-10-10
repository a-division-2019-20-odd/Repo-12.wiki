**Below are the identified and prioritised Objectives**
****
 1. Automaticity
1.  User friendly
1.  Portability
1.  Tight wrap

**Assign weightage for the stated objectives**
    
****
  | s.no | Objectives  | Weightage |
  |------|-------------|-----------|
  |  01  | Automaticity|   6       |
  |  02  | Userfriendly|     9     |
  |  03  | Portability |     2     |
  |  04  | Tight Wrap  |     4     |

**PUGH chart**

****
|  objectives  | Design idea 1 |Design idea 2| Design idea 3 | Design idea 4 |
|--------------|---------------|-------------|---------------|---------------|
| Automaticity   |   +          |  Datum        |  -          |     +         |
| User friendly|    -          |  Datum           |  +            |   ++            |
|Portability   |     -          |  Datum           |   --            |   -            |
|Tight wrap    |     +         |  Datum           |   +            |   ++            |
|  + Score     |     10         |             |      13         |    32           |
| - Score      |     11          |             |     10          |   2            |
|    Total     |       -1        |     0        |     3          |  30             |

The Best Concept selected is Design idea 4

**Justifications**:
****
| Design idea No.      | Objectives   | Score given | Justifications| 
|----------------------|--------------|-------------|---------------|
|    1.                | Automaticity   |   6        |               |
|                      | User friendly|     9        |               |
|                      |  Portability |     2        |               |
|                      | Tight wrap   |     4        |               |
|     2.               | Automaticity   |    0         |        Datum           |
|                      | User friendly|      0       |          Datum         |
|                      |  Portability |      0       |          Datum         |
|                      | Tight wrap   |      0       |          Datum         |
|      3.              | Automaticity   |   6          |               |
|                      | User friendly|     9        |               |
|                           |  Portability |     4        |               |
|                      | Tight wrap   |     4        |               |
|       4.             | Automaticity   |   6          | As in the selected machine transportation is done by             conveyor belt  and the sealing is done by the sealing machine|
|                      | User friendly|     18        | As the folding and sealing is done by the machine itself,the manual work is to put the chocolate   |
|                      |  Portability |     2        |  portability is not that much necessary             |
|                      | Tight wrap   |      8       |  Tight wrapping doesn't make that difference when compared with  loose wrapping|
                                                                  


**Selected design** :
****
According to the scores given to the conceptual designs in pugh chart, Design 4  is the most appropriate for chocolate wrapping.
![](https://github.com/a-division-2019-20-odd/Repo-12/blob/master/IMG_20190930_100411.jpg)
![](https://github.com/a-division-2019-20-odd/Repo-12/blob/master/IMG_20190930_100421_1.jpg)
![](https://github.com/a-division-2019-20-odd/Repo-12/blob/master/IMG_20191010_153900.jpg)


**Clustering of Subfunctions and Functions into sub system in glass box/functional tree**:
****
![](https://github.com/a-division-2019-20-odd/Repo-12/blob/master/IMG_20191003_000159_1.jpg)

**Identified list of subsystems :**
****
|S.I no|   Subsystem name  |
|------|-------------------|
|   1. |   Input           |
|   2. |   Processing      |
|   3. | Completion Of Process|

**Functional tree vs Component Hierarchy :**
****
Subsystem 1:

|Function| Components used |
|--------|-----------------|
|Sense the chocolate|I.R sensor|
|Accept the chocolate|conveyor belt,DC motor,screws|

Subsystem 2

|Function| Components used|
|-------|-------|
|wrapping the chocolate|rollers,conveyor belt,DC motor,battery,nichrome wire,cutting blade|
|collection of wrapped chocolate|container/bucket|

Subsystem 3

|Function|Components used|
|--------|-----|
|dispensing the chocolate|conveyor belt, DC motor|
|alert the user|LED, IR sensor, wires|

**System Interaction Details Table**
****

|S1| S2| S3 |
|-----|-----|-----|
|Material| yes |No |
|Energy| yes|No |
|Data | yes|No |

|S2| S1| S3 |
|-----|-----|-----|
|Material| yes |yes |
|Energy| yes|yes |
|Data | yes|No |

|S3| S1| S2 |
|-----|-----|-----|
|Material| no |yes |
|Energy| no|yes |
|Data | no|no |

Material- The unwrapped chocolate which the user provides goes from subsystem 1 to subsystem 2, where it gets wrapped. 

Energy- Electrical energy is provided to subsystem 2 from subsystem 1, part of which then gets converted into mechanical energy. 

Data- Data from IR sensor to detect the chocolate is shared with subsystem 2 after which the wrapping takes place. 

Material- The wrapped chocolate is further sent to subsystem 3 from subsystem 2 for dispensing. 

Energy- Electrical energy is provided to the subsystem 3 for running of the DC motors. 

Data- No data sharing takes place between subsystem 2 and 3.

**System Interaction Details**
****
Interaction Details:

1.Material Interaction-
   Unwrapped chocolate goes from the 'Input' subsystem to the 'Processing' subsystem where the wrapping takes place and then the wrapped chocolate enters the 'Completion of Process' subsystem for dispensing.

2.Energy Interaction-
      Energy interactions are taking place between one subsystem and the other. Electrical energy which enters is converted into mechanical energy in the second subsystem and in third subsystem electrical energy is converted into light energy to alert the user.

3.Data interaction-
        Data is shared between the subsystems for the proper working of the constituent parts of the system and for the work to happen in a synced manner.
