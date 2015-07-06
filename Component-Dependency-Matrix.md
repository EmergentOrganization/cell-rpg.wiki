Read as row depends on column (i.e. read across the column to find dependencies for each component).

            |Bullet|Dialog|Graphics|Movement|Physics|Sprite|Weapon|
------------|:----:|:----:|:------:|:------:|:-----:|:----:|:----:|
**Bullet**  |  -   |      |        |    R   |       |      |      |
**Dialog**  |      |  -   |        |        |       |      |      |
**Graphics**|      |      |  -     |    R   |       |  RE  |      |
**Movement**|      |      |        |  -     |       |      |      |
**Physics** |      |      |        |    R   |  -    |      |      |
**Sprite**  |      |      |        |    R   |       |  -   |      |
**Weapon**  |      |      |        |    R   |       |      |  -   |

**LEGEND**:
* R : requires
* E : Class Extends 