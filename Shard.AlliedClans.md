![](https://github.com/Ex-o/Silkroad-Database-Documentation/blob/master/Images/C_AlliedClans.png)

This table is basically where _**Unions**_ are stored. 

Table Name: **Shard._AlliedClans**

|      Column     | DataType |  Keys  |         Dependencies        |
|:---------------:|:--------:|:------:|:---------------------------:|
|        ID       |    int   | Entity |                             |
|      Ally1      |    int   |        | [SHARD].[dbo].[_Guild].[ID] |
|      Ally2      |    int   |        | [SHARD].[dbo].[_Guild].[ID] |
|      Ally3      |    int   |        | [SHARD].[dbo].[_Guild].[ID] |
|      Ally4      |    int   |        | [SHARD].[dbo].[_Guild].[ID] |
|      Ally5      |    int   |        | [SHARD].[dbo].[_Guild].[ID] |
|      Ally6      |    int   |        | [SHARD].[dbo].[_Guild].[ID] |
|      Ally7      |    int   |        | [SHARD].[dbo].[_Guild].[ID] |
|      Ally8      |    int   |        | [SHARD].[dbo].[_Guild].[ID] |
| FoundataionDate | DateTime |        |                             |
|   LastCrestRev  |    int   |        |                             |
|   CurCrestRev   |    int   |        |                             |

