Welcome to the MySQLAndDotNetDemo wiki!

 Fix T4 BUG For MySql
2015年11月18日
17:08
https://github.com/toptensoftware/PetaPoco/issues/140
用T4模版 会生成用户下的所有的数据库表 ，以下是解决方案 在PetaPoco.Core.ttinclude文件中
In MySqlSchemaReader:
const string TABLE_SQL=@"
SELECT *
FROM information_schema.tables
WHERE (table_type='BASE TABLE' OR table_type='VIEW') and TABLE_SCHEMA=database()
";

来自 <https://github.com/toptensoftware/PetaPoco/issues/140> 

解决T4 在mysql下不能生成Guid的问题：
在Core.ttinclude 中的static string GetPropertyType(DataRow row)方法  大概在 第1144行  加入判断

    case "char":
	      if(row["CHARACTER_MAXIMUM_LENGTH"].ToString()=="36")
		  {
			 propType="Guid";
		  }
		  break;
		会自动生成Guid
