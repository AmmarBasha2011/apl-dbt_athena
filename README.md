Last updated: 2026-12-25

# مكتبة dbt_athena للغة APL

مكتبة dbt_athena للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `dbt`.

## التثبيت

```
عمار مكتبة تحميل dbt_athena
```

أو من داخل مشروعك:

```apl
استورد dbt
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `dbt`، فلازم تكون متسطبة:

```
pip install dbt-athena
```

## الكلمات اللي بتضيفها

**251 عنصراً عربياً** (الدوال: 206، الثوابت: 45).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `مكتبة_ادابتيرس_اثينا_إعداد_اثينا_سبارك_سيسيون_إعداد` | `dbt.adapters.athena.config.AthenaSparkSessionConfig` | دالة |
| `مكتبة_ادابتيرس_اثينا_إعداد_اثينا_سبارك_سيسيون_إعداد_جلب_بولينج_ينتيرفال` | `dbt.adapters.athena.config.AthenaSparkSessionConfig.get_polling_interval` | دالة |
| `مكتبة_ادابتيرس_اثينا_إعداد_اثينا_سبارك_سيسيون_إعداد_ضبط_بولينج_ينتيرفال` | `dbt.adapters.athena.config.AthenaSparkSessionConfig.set_polling_interval` | دالة |
| `مكتبة_ادابتيرس_اثينا_إعداد_اثينا_سبارك_سيسيون_إعداد_ضبط_مهلة` | `dbt.adapters.athena.config.AthenaSparkSessionConfig.set_timeout` | دالة |
| `مكتبة_ادابتيرس_اثينا_إعداد_اثينا_سبارك_سيسيون_إعداد_ضبط_ينجين_إعداد` | `dbt.adapters.athena.config.AthenaSparkSessionConfig.set_engine_config` | دالة |
| `مكتبة_ادابتيرس_اثينا_بيثون_سوبميسيونس_اثينا_بيثون_جوب_هيلبير` | `dbt.adapters.athena.python_submissions.AthenaPythonJobHelper` | دالة |
| `مكتبة_ادابتيرس_اثينا_بيثون_سوبميسيونس_اثينا_بيثون_جوب_هيلبير_اثينا_كلينت` | `dbt.adapters.athena.python_submissions.AthenaPythonJobHelper.athena_client` | دالة |
| `مكتبة_ادابتيرس_اثينا_بيثون_سوبميسيونس_اثينا_بيثون_جوب_هيلبير_بول_ونتيل_سيسيون_يدل` | `dbt.adapters.athena.python_submissions.AthenaPythonJobHelper.poll_until_session_idle` | دالة |
| `مكتبة_ادابتيرس_اثينا_بيثون_سوبميسيونس_اثينا_بيثون_جوب_هيلبير_بول_ونتيل_يكسيكوتيون_كومبليتيون` | `dbt.adapters.athena.python_submissions.AthenaPythonJobHelper.poll_until_execution_completion` | دالة |
| `مكتبة_ادابتيرس_اثينا_بيثون_سوبميسيونس_اثينا_بيثون_جوب_هيلبير_بولينج_ينتيرفال` | `dbt.adapters.athena.python_submissions.AthenaPythonJobHelper.polling_interval` | دالة |
| `مكتبة_ادابتيرس_اثينا_بيثون_سوبميسيونس_اثينا_بيثون_جوب_هيلبير_جلب_كورينت_سيسيون_ستاتوس` | `dbt.adapters.athena.python_submissions.AthenaPythonJobHelper.get_current_session_status` | دالة |
| `مكتبة_ادابتيرس_اثينا_بيثون_سوبميسيونس_اثينا_بيثون_جوب_هيلبير_سوبميت` | `dbt.adapters.athena.python_submissions.AthenaPythonJobHelper.submit` | دالة |
| `مكتبة_ادابتيرس_اثينا_بيثون_سوبميسيونس_اثينا_بيثون_جوب_هيلبير_سيسيون_يد` | `dbt.adapters.athena.python_submissions.AthenaPythonJobHelper.session_id` | دالة |
| `مكتبة_ادابتيرس_اثينا_بيثون_سوبميسيونس_اثينا_بيثون_جوب_هيلبير_مهلة` | `dbt.adapters.athena.python_submissions.AthenaPythonJobHelper.timeout` | دالة |
| `مكتبة_ادابتيرس_اثينا_بيثون_سوبميسيونس_اثينا_بيثون_جوب_هيلبير_ينجين_إعداد` | `dbt.adapters.athena.python_submissions.AthenaPythonJobHelper.engine_config` | دالة |
| `مكتبة_ادابتيرس_اثينا_ريلاتيون_اثينا_تضمين_بوليسي` | `dbt.adapters.athena.relation.AthenaIncludePolicy` | دالة |
| `مكتبة_ادابتيرس_اثينا_ريلاتيون_اثينا_تضمين_بوليسي_إلى_قاموس` | `dbt.adapters.athena.relation.AthenaIncludePolicy.to_dict` | دالة |
| `مكتبة_ادابتيرس_اثينا_ريلاتيون_اثينا_تضمين_بوليسي_إلى_مسجباك` | `dbt.adapters.athena.relation.AthenaIncludePolicy.to_msgpack` | دالة |
| `مكتبة_ادابتيرس_اثينا_ريلاتيون_اثينا_تضمين_بوليسي_فروم_قاموس` | `dbt.adapters.athena.relation.AthenaIncludePolicy.from_dict` | دالة |
| `مكتبة_ادابتيرس_اثينا_ريلاتيون_اثينا_تضمين_بوليسي_فروم_مسجباك` | `dbt.adapters.athena.relation.AthenaIncludePolicy.from_msgpack` | دالة |
| `مكتبة_ادابتيرس_اثينا_ريلاتيون_اثينا_ريلاتيون` | `dbt.adapters.athena.relation.AthenaRelation` | دالة |
| `مكتبة_ادابتيرس_اثينا_ريلاتيون_اثينا_ريلاتيون_إلى_قاموس` | `dbt.adapters.athena.relation.AthenaRelation.to_dict` | دالة |
| `مكتبة_ادابتيرس_اثينا_ريلاتيون_اثينا_ريلاتيون_إلى_مسجباك` | `dbt.adapters.athena.relation.AthenaRelation.to_msgpack` | دالة |
| `مكتبة_ادابتيرس_اثينا_ريلاتيون_اثينا_ريلاتيون_ريندير_بور` | `dbt.adapters.athena.relation.AthenaRelation.render_pure` | دالة |
| `مكتبة_ادابتيرس_اثينا_ريلاتيون_اثينا_ريلاتيون_ريندير_هيف` | `dbt.adapters.athena.relation.AthenaRelation.render_hive` | دالة |
| `مكتبة_ادابتيرس_اثينا_ريلاتيون_اثينا_ريلاتيون_فروم_قاموس` | `dbt.adapters.athena.relation.AthenaRelation.from_dict` | دالة |
| `مكتبة_ادابتيرس_اثينا_ريلاتيون_اثينا_ريلاتيون_فروم_مسجباك` | `dbt.adapters.athena.relation.AthenaRelation.from_msgpack` | دالة |
| `مكتبة_ادابتيرس_اثينا_ريلاتيون_اثينا_ستشيما_سيرتش_طبّق` | `dbt.adapters.athena.relation.AthenaSchemaSearchMap` | دالة |
| `مكتبة_ادابتيرس_اثينا_ريلاتيون_اثينا_ستشيما_سيرتش_طبّق_أضف` | `dbt.adapters.athena.relation.AthenaSchemaSearchMap.add` | دالة |
| `مكتبة_ادابتيرس_اثينا_ريلاتيون_اثينا_هيف_تضمين_بوليسي` | `dbt.adapters.athena.relation.AthenaHiveIncludePolicy` | دالة |
| `مكتبة_ادابتيرس_اثينا_ريلاتيون_اثينا_هيف_تضمين_بوليسي_إلى_قاموس` | `dbt.adapters.athena.relation.AthenaHiveIncludePolicy.to_dict` | دالة |
| `مكتبة_ادابتيرس_اثينا_ريلاتيون_اثينا_هيف_تضمين_بوليسي_إلى_مسجباك` | `dbt.adapters.athena.relation.AthenaHiveIncludePolicy.to_msgpack` | دالة |
| `مكتبة_ادابتيرس_اثينا_ريلاتيون_اثينا_هيف_تضمين_بوليسي_فروم_قاموس` | `dbt.adapters.athena.relation.AthenaHiveIncludePolicy.from_dict` | دالة |
| `مكتبة_ادابتيرس_اثينا_ريلاتيون_اثينا_هيف_تضمين_بوليسي_فروم_مسجباك` | `dbt.adapters.athena.relation.AthenaHiveIncludePolicy.from_msgpack` | دالة |
| `مكتبة_ادابتيرس_اثينا_ريلاتيون_تابل_نوع` | `dbt.adapters.athena.relation.TableType` | دالة |
| `مكتبة_ادابتيرس_اثينا_ريلاتيون_تابل_نوع_هل_فيسيكال` | `dbt.adapters.athena.relation.TableType.is_physical` | دالة |
| `مكتبة_ادابتيرس_اثينا_ريلاتيون_جلب_تابل_نوع` | `dbt.adapters.athena.relation.get_table_type` | دالة |
| `مكتبة_ادابتيرس_اثينا_س_3_S_3_بيانات_نامينج` | `dbt.adapters.athena.s3.S3DataNaming` | دالة |
| `مكتبة_ادابتيرس_اثينا_سيسيون_اثينا_سبارك_سيسيون_ماناجير` | `dbt.adapters.athena.session.AthenaSparkSessionManager` | دالة |
| `مكتبة_ادابتيرس_اثينا_سيسيون_اثينا_سبارك_سيسيون_ماناجير_اثينا_كلينت` | `dbt.adapters.athena.session.AthenaSparkSessionManager.athena_client` | دالة |
| `مكتبة_ادابتيرس_اثينا_سيسيون_اثينا_سبارك_سيسيون_ماناجير_احذف_تيرميناتيد_سيسيون` | `dbt.adapters.athena.session.AthenaSparkSessionManager.remove_terminated_session` | دالة |
| `مكتبة_ادابتيرس_اثينا_سيسيون_اثينا_سبارك_سيسيون_ماناجير_بدء_سيسيون` | `dbt.adapters.athena.session.AthenaSparkSessionManager.start_session` | دالة |
| `مكتبة_ادابتيرس_اثينا_سيسيون_اثينا_سبارك_سيسيون_ماناجير_بول_ونتيل_سيسيون_كريتيون` | `dbt.adapters.athena.session.AthenaSparkSessionManager.poll_until_session_creation` | دالة |
| `مكتبة_ادابتيرس_اثينا_سيسيون_اثينا_سبارك_سيسيون_ماناجير_جلب_سيسيون_ستاتوس` | `dbt.adapters.athena.session.AthenaSparkSessionManager.get_session_status` | دالة |
| `مكتبة_ادابتيرس_اثينا_سيسيون_اثينا_سبارك_سيسيون_ماناجير_جلب_سيسيون_يد` | `dbt.adapters.athena.session.AthenaSparkSessionManager.get_session_id` | دالة |
| `مكتبة_ادابتيرس_اثينا_سيسيون_اثينا_سبارك_سيسيون_ماناجير_سبارك_ثريدس` | `dbt.adapters.athena.session.AthenaSparkSessionManager.spark_threads` | دالة |
| `مكتبة_ادابتيرس_اثينا_سيسيون_اثينا_سبارك_سيسيون_ماناجير_سبارك_ورك_جمّع` | `dbt.adapters.athena.session.AthenaSparkSessionManager.spark_work_group` | دالة |
| `مكتبة_ادابتيرس_اثينا_سيسيون_اثينا_سبارك_سيسيون_ماناجير_سيسيون_ديسكريبتيون` | `dbt.adapters.athena.session.AthenaSparkSessionManager.session_description` | دالة |
| `مكتبة_ادابتيرس_اثينا_سيسيون_اثينا_سبارك_سيسيون_ماناجير_ضبط_سبارك_سيسيون_حمّل` | `dbt.adapters.athena.session.AthenaSparkSessionManager.set_spark_session_load` | دالة |
| `مكتبة_ادابتيرس_اثينا_سيسيون_جلب_بوتو_3_سيسيون` | `dbt.adapters.athena.session.get_boto3_session` | دالة |
| `مكتبة_ادابتيرس_اثينا_سيسيون_جلب_بوتو_3_سيسيون_فروم_كريدينتيالس` | `dbt.adapters.athena.session.get_boto3_session_from_credentials` | دالة |
| `مكتبة_ادابتيرس_اثينا_كولومن_اثينا_كولومن` | `dbt.adapters.athena.column.AthenaColumn` | دالة |
| `مكتبة_ادابتيرس_اثينا_كولومن_اثينا_كولومن_اري_نوع` | `dbt.adapters.athena.column.AthenaColumn.array_type` | دالة |
| `مكتبة_ادابتيرس_اثينا_كولومن_اثينا_كولومن_اري_ينير_نوع` | `dbt.adapters.athena.column.AthenaColumn.array_inner_type` | دالة |
| `مكتبة_ادابتيرس_اثينا_كولومن_اثينا_كولومن_بيناري_نوع` | `dbt.adapters.athena.column.AthenaColumn.binary_type` | دالة |
| `مكتبة_ادابتيرس_اثينا_كولومن_اثينا_كولومن_تيميستامب_نوع` | `dbt.adapters.athena.column.AthenaColumn.timestamp_type` | دالة |
| `مكتبة_ادابتيرس_اثينا_كولومن_اثينا_كولومن_نص_حجم` | `dbt.adapters.athena.column.AthenaColumn.string_size` | دالة |
| `مكتبة_ادابتيرس_اثينا_كولومن_اثينا_كولومن_نص_نوع` | `dbt.adapters.athena.column.AthenaColumn.string_type` | دالة |
| `مكتبة_ادابتيرس_اثينا_كولومن_اثينا_كولومن_هل_اري` | `dbt.adapters.athena.column.AthenaColumn.is_array` | دالة |
| `مكتبة_ادابتيرس_اثينا_كولومن_اثينا_كولومن_هل_بيناري` | `dbt.adapters.athena.column.AthenaColumn.is_binary` | دالة |
| `مكتبة_ادابتيرس_اثينا_كولومن_اثينا_كولومن_هل_تيميستامب` | `dbt.adapters.athena.column.AthenaColumn.is_timestamp` | دالة |
| `مكتبة_ادابتيرس_اثينا_كولومن_اثينا_كولومن_هل_نص` | `dbt.adapters.athena.column.AthenaColumn.is_string` | دالة |
| `مكتبة_ادابتيرس_اثينا_كولومن_اثينا_كولومن_هل_يسيبيرج` | `dbt.adapters.athena.column.AthenaColumn.is_iceberg` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_ادابتير_ريسبونس` | `dbt.adapters.athena.connections.AthenaAdapterResponse` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_ادابتير_ريسبونس_إلى_قاموس` | `dbt.adapters.athena.connections.AthenaAdapterResponse.to_dict` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_ادابتير_ريسبونس_إلى_مسجباك` | `dbt.adapters.athena.connections.AthenaAdapterResponse.to_msgpack` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_ادابتير_ريسبونس_فروم_قاموس` | `dbt.adapters.athena.connections.AthenaAdapterResponse.from_dict` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_ادابتير_ريسبونس_فروم_مسجباك` | `dbt.adapters.athena.connections.AthenaAdapterResponse.from_msgpack` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_باراميتير_فورماتير` | `dbt.adapters.athena.connections.AthenaParameterFormatter` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_باراميتير_فورماتير_فورمات` | `dbt.adapters.athena.connections.AthenaParameterFormatter.format` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كريدينتيالس` | `dbt.adapters.athena.connections.AthenaCredentials` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كريدينتيالس_إلى_قاموس` | `dbt.adapters.athena.connections.AthenaCredentials.to_dict` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كريدينتيالس_إلى_مسجباك` | `dbt.adapters.athena.connections.AthenaCredentials.to_msgpack` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كريدينتيالس_فروم_قاموس` | `dbt.adapters.athena.connections.AthenaCredentials.from_dict` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كريدينتيالس_فروم_مسجباك` | `dbt.adapters.athena.connections.AthenaCredentials.from_msgpack` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كورسور` | `dbt.adapters.athena.connections.AthenaCursor` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كورسور_فيتشال` | `dbt.adapters.athena.connections.AthenaCursor.fetchall` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كورسور_فيتشماني` | `dbt.adapters.athena.connections.AthenaCursor.fetchmany` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كورسور_فيتشون` | `dbt.adapters.athena.connections.AthenaCursor.fetchone` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كورسور_كانسيل` | `dbt.adapters.athena.connections.AthenaCursor.cancel` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كورسور_يكسيكوت` | `dbt.adapters.athena.connections.AthenaCursor.execute` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كونيكتيون` | `dbt.adapters.athena.connections.AthenaConnection` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كونيكتيون_إلى_قاموس` | `dbt.adapters.athena.connections.AthenaConnection.to_dict` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كونيكتيون_إلى_مسجباك` | `dbt.adapters.athena.connections.AthenaConnection.to_msgpack` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كونيكتيون_فروم_قاموس` | `dbt.adapters.athena.connections.AthenaConnection.from_dict` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كونيكتيون_فروم_مسجباك` | `dbt.adapters.athena.connections.AthenaConnection.from_msgpack` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كونيكتيون_كانسيل` | `dbt.adapters.athena.connections.AthenaConnection.cancel` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كونيكتيون_كورسور` | `dbt.adapters.athena.connections.AthenaConnection.cursor` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كونيكتيون_كونيكت` | `dbt.adapters.athena.connections.AthenaConnection.connect` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كونيكتيون_ماناجير` | `dbt.adapters.athena.connections.AthenaConnectionManager` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كونيكتيون_ماناجير_أضف_بداية_كويري` | `dbt.adapters.athena.connections.AthenaConnectionManager.add_begin_query` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كونيكتيون_ماناجير_أضف_كوميت_كويري` | `dbt.adapters.athena.connections.AthenaConnectionManager.add_commit_query` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كونيكتيون_ماناجير_استثناء_هاندلير` | `dbt.adapters.athena.connections.AthenaConnectionManager.exception_handler` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كونيكتيون_ماناجير_افتح` | `dbt.adapters.athena.connections.AthenaConnectionManager.open` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كونيكتيون_ماناجير_بداية` | `dbt.adapters.athena.connections.AthenaConnectionManager.begin` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كونيكتيون_ماناجير_بروسيس_كويري_إحصاءات` | `dbt.adapters.athena.connections.AthenaConnectionManager.process_query_stats` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كونيكتيون_ماناجير_بيانات_نوع_كود_إلى_اسم` | `dbt.adapters.athena.connections.AthenaConnectionManager.data_type_code_to_name` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كونيكتيون_ماناجير_جلب_ريسبونس` | `dbt.adapters.athena.connections.AthenaConnectionManager.get_response` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كونيكتيون_ماناجير_ضبط_كويري_هيدير` | `dbt.adapters.athena.connections.AthenaConnectionManager.set_query_header` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كونيكتيون_ماناجير_كانسيل` | `dbt.adapters.athena.connections.AthenaConnectionManager.cancel` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كونيكتيون_ماناجير_كوميت` | `dbt.adapters.athena.connections.AthenaConnectionManager.commit` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_نتيجة_ضبط` | `dbt.adapters.athena.connections.AthenaResultSet` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_ادابتير_ريسبونس` | `dbt.adapters.athena.connections_legacy.AthenaAdapterResponse` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_ادابتير_ريسبونس_إلى_قاموس` | `dbt.adapters.athena.connections_legacy.AthenaAdapterResponse.to_dict` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_ادابتير_ريسبونس_إلى_مسجباك` | `dbt.adapters.athena.connections_legacy.AthenaAdapterResponse.to_msgpack` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_ادابتير_ريسبونس_فروم_قاموس` | `dbt.adapters.athena.connections_legacy.AthenaAdapterResponse.from_dict` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_ادابتير_ريسبونس_فروم_مسجباك` | `dbt.adapters.athena.connections_legacy.AthenaAdapterResponse.from_msgpack` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_باراميتير_فورماتير` | `dbt.adapters.athena.connections_legacy.AthenaParameterFormatter` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_باراميتير_فورماتير_فورمات` | `dbt.adapters.athena.connections_legacy.AthenaParameterFormatter.format` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_كريدينتيالس` | `dbt.adapters.athena.connections_legacy.AthenaCredentials` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_كريدينتيالس_إلى_قاموس` | `dbt.adapters.athena.connections_legacy.AthenaCredentials.to_dict` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_كريدينتيالس_إلى_مسجباك` | `dbt.adapters.athena.connections_legacy.AthenaCredentials.to_msgpack` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_كريدينتيالس_فروم_قاموس` | `dbt.adapters.athena.connections_legacy.AthenaCredentials.from_dict` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_كريدينتيالس_فروم_مسجباك` | `dbt.adapters.athena.connections_legacy.AthenaCredentials.from_msgpack` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_كورسور` | `dbt.adapters.athena.connections_legacy.AthenaCursor` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_كورسور_كانسيل` | `dbt.adapters.athena.connections_legacy.AthenaCursor.cancel` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_كورسور_يكسيكوت` | `dbt.adapters.athena.connections_legacy.AthenaCursor.execute` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_كونيكتيون` | `dbt.adapters.athena.connections_legacy.AthenaConnection` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_كونيكتيون_كانسيل` | `dbt.adapters.athena.connections_legacy.AthenaConnection.cancel` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_كونيكتيون_كورسور` | `dbt.adapters.athena.connections_legacy.AthenaConnection.cursor` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_كونيكتيون_ماناجير` | `dbt.adapters.athena.connections_legacy.AthenaConnectionManager` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_كونيكتيون_ماناجير_أضف_بداية_كويري` | `dbt.adapters.athena.connections_legacy.AthenaConnectionManager.add_begin_query` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_كونيكتيون_ماناجير_أضف_كوميت_كويري` | `dbt.adapters.athena.connections_legacy.AthenaConnectionManager.add_commit_query` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_كونيكتيون_ماناجير_استثناء_هاندلير` | `dbt.adapters.athena.connections_legacy.AthenaConnectionManager.exception_handler` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_كونيكتيون_ماناجير_افتح` | `dbt.adapters.athena.connections_legacy.AthenaConnectionManager.open` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_كونيكتيون_ماناجير_بداية` | `dbt.adapters.athena.connections_legacy.AthenaConnectionManager.begin` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_كونيكتيون_ماناجير_بروسيس_كويري_إحصاءات` | `dbt.adapters.athena.connections_legacy.AthenaConnectionManager.process_query_stats` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_كونيكتيون_ماناجير_بيانات_نوع_كود_إلى_اسم` | `dbt.adapters.athena.connections_legacy.AthenaConnectionManager.data_type_code_to_name` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_كونيكتيون_ماناجير_جلب_ريسبونس` | `dbt.adapters.athena.connections_legacy.AthenaConnectionManager.get_response` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_كونيكتيون_ماناجير_ضبط_كويري_هيدير` | `dbt.adapters.athena.connections_legacy.AthenaConnectionManager.set_query_header` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_كونيكتيون_ماناجير_كانسيل` | `dbt.adapters.athena.connections_legacy.AthenaConnectionManager.cancel` | دالة |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_كونيكتيون_ماناجير_كوميت` | `dbt.adapters.athena.connections_legacy.AthenaConnectionManager.commit` | دالة |
| `مكتبة_ادابتيرس_اثينا_كويري_هيديرس_اثينا_ماكرو_كويري_نص_سيتير` | `dbt.adapters.athena.query_headers.AthenaMacroQueryStringSetter` | دالة |
| `مكتبة_ادابتيرس_اثينا_لاكيفورماتيون_بيانات_سيل_فيلتيرس_إعداد` | `dbt.adapters.athena.lakeformation.DataCellFiltersConfig` | دالة |
| `مكتبة_ادابتيرس_اثينا_لاكيفورماتيون_صفّي_إعداد` | `dbt.adapters.athena.lakeformation.FilterConfig` | دالة |
| `مكتبة_ادابتيرس_اثينا_لاكيفورماتيون_صفّي_إعداد_إلى_ابي_ريبر` | `dbt.adapters.athena.lakeformation.FilterConfig.to_api_repr` | دالة |
| `مكتبة_ادابتيرس_اثينا_لاكيفورماتيون_صفّي_إعداد_إلى_حدّث` | `dbt.adapters.athena.lakeformation.FilterConfig.to_update` | دالة |
| `مكتبة_ادابتيرس_اثينا_لاكيفورماتيون_لف_بيرميسيونس` | `dbt.adapters.athena.lakeformation.LfPermissions` | دالة |
| `مكتبة_ادابتيرس_اثينا_لاكيفورماتيون_لف_بيرميسيونس_بروسيس_بيرميسيونس` | `dbt.adapters.athena.lakeformation.LfPermissions.process_permissions` | دالة |
| `مكتبة_ادابتيرس_اثينا_لاكيفورماتيون_لف_بيرميسيونس_بروسيس_فيلتيرس` | `dbt.adapters.athena.lakeformation.LfPermissions.process_filters` | دالة |
| `مكتبة_ادابتيرس_اثينا_لاكيفورماتيون_لف_بيرميسيونس_جلب_فيلتيرس` | `dbt.adapters.athena.lakeformation.LfPermissions.get_filters` | دالة |
| `مكتبة_ادابتيرس_اثينا_لاكيفورماتيون_لف_تاجس_إعداد` | `dbt.adapters.athena.lakeformation.LfTagsConfig` | دالة |
| `مكتبة_ادابتيرس_اثينا_لاكيفورماتيون_لف_تاجس_ماناجير` | `dbt.adapters.athena.lakeformation.LfTagsManager` | دالة |
| `مكتبة_ادابتيرس_اثينا_لاكيفورماتيون_لف_تاجس_ماناجير_بروسيس_لف_تاجس` | `dbt.adapters.athena.lakeformation.LfTagsManager.process_lf_tags` | دالة |
| `مكتبة_ادابتيرس_اثينا_لاكيفورماتيون_لف_تاجس_ماناجير_بروسيس_لف_تاجس_داتاباس` | `dbt.adapters.athena.lakeformation.LfTagsManager.process_lf_tags_database` | دالة |
| `مكتبة_ادابتيرس_اثينا_لاكيفورماتيون_لف_جرانتس_إعداد` | `dbt.adapters.athena.lakeformation.LfGrantsConfig` | دالة |
| `مكتبة_ادابتيرس_اثينا_وتيلس_اثينا_كاتالوج_نوع` | `dbt.adapters.athena.utils.AthenaCatalogType` | دالة |
| `مكتبة_ادابتيرس_اثينا_وتيلس_جلب_تشونكس` | `dbt.adapters.athena.utils.get_chunks` | دالة |
| `مكتبة_ادابتيرس_اثينا_وتيلس_جلب_كاتالوج_نوع` | `dbt.adapters.athena.utils.get_catalog_type` | دالة |
| `مكتبة_ادابتيرس_اثينا_وتيلس_جلب_كاتالوج_يد` | `dbt.adapters.athena.utils.get_catalog_id` | دالة |
| `مكتبة_ادابتيرس_اثينا_وتيلس_سترينجيفي_تابل_باراميتير_قيمة` | `dbt.adapters.athena.utils.stringify_table_parameter_value` | دالة |
| `مكتبة_ادابتيرس_اثينا_وتيلس_كلين_سقل_كومينت` | `dbt.adapters.athena.utils.clean_sql_comment` | دالة |
| `مكتبة_ادابتيرس_اثينا_وتيلس_مقطع_يتيرابل` | `dbt.adapters.athena.utils.chunk_iterable` | دالة |
| `مكتبة_ادابتيرس_اثينا_وتيلس_هل_فاليد_تابل_باراميتير_مفتاح` | `dbt.adapters.athena.utils.is_valid_table_parameter_key` | دالة |
| `مكتبة_ادابتيرس_اثينا_وتيلس_يليبسيس_كومينت` | `dbt.adapters.athena.utils.ellipsis_comment` | دالة |
| `مكتبة_ادابتيرس_اثينا_يكسيبتيونس_S_3_لوكاتيون_استثناء` | `dbt.adapters.athena.exceptions.S3LocationException` | دالة |
| `مكتبة_ادابتيرس_اثينا_يكسيبتيونس_اثينا_خطأ` | `dbt.adapters.athena.exceptions.AthenaError` | دالة |
| `مكتبة_ادابتيرس_اثينا_يكسيبتيونس_اثينا_كويري_فيليد_خطأ` | `dbt.adapters.athena.exceptions.AthenaQueryFailedError` | دالة |
| `مكتبة_ادابتيرس_اثينا_يكسيبتيونس_اثينا_كويري_كانسيليد_خطأ` | `dbt.adapters.athena.exceptions.AthenaQueryCancelledError` | دالة |
| `مكتبة_ادابتيرس_اثينا_يكسيبتيونس_سنابشوت_ميجراتيون_ريكويريد` | `dbt.adapters.athena.exceptions.SnapshotMigrationRequired` | دالة |
| `مكتبة_ادابتيرس_اثينا_يكسيبتيونس_كانسيليد_كويري_استثناء` | `dbt.adapters.athena.exceptions.CancelledQueryException` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_إعداد` | `dbt.adapters.athena.impl.AthenaConfig` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_إعداد_إلى_قاموس` | `dbt.adapters.athena.impl.AthenaConfig.to_dict` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_إعداد_إلى_مسجباك` | `dbt.adapters.athena.impl.AthenaConfig.to_msgpack` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_إعداد_فروم_قاموس` | `dbt.adapters.athena.impl.AthenaConfig.from_dict` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_إعداد_فروم_مسجباك` | `dbt.adapters.athena.impl.AthenaConfig.from_msgpack` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير` | `dbt.adapters.athena.impl.AthenaAdapter` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_أسقط_جلوي_داتاباس` | `dbt.adapters.athena.impl.AthenaAdapter.drop_glue_database` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_أضف_لف_تاجس` | `dbt.adapters.athena.impl.AthenaAdapter.add_lf_tags` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_أضف_لف_تاجس_إلى_داتاباس` | `dbt.adapters.athena.impl.AthenaAdapter.add_lf_tags_to_database` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_ابلي_لف_جرانتس` | `dbt.adapters.athena.impl.AthenaAdapter.apply_lf_grants` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_احذف_فروم_جلوي_كاتالوج` | `dbt.adapters.athena.impl.AthenaAdapter.delete_from_glue_catalog` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_احذف_فروم_س_3` | `dbt.adapters.athena.impl.AthenaAdapter.delete_from_s3` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_انتهاء_جلوي_تابل_فيرسيونس` | `dbt.adapters.athena.impl.AthenaAdapter.expire_glue_table_versions` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_بولك_احذف_فروم_س_3` | `dbt.adapters.athena.impl.AthenaAdapter.bulk_delete_from_s3` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_بيرسيست_دوكس_إلى_جلوي` | `dbt.adapters.athena.impl.AthenaAdapter.persist_docs_to_glue` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_تاريخ_فونكتيون` | `dbt.adapters.athena.impl.AthenaAdapter.date_function` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_تشيك_ستشيما_يكسيستس` | `dbt.adapters.athena.impl.AthenaAdapter.check_schema_exists` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_جلب_جلوي_تابل` | `dbt.adapters.athena.impl.AthenaAdapter.get_glue_table` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_جلب_جلوي_تابل_لوكاتيون` | `dbt.adapters.athena.impl.AthenaAdapter.get_glue_table_location` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_جلب_جلوي_تابل_نوع` | `dbt.adapters.athena.impl.AthenaAdapter.get_glue_table_type` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_جلب_كولومنس_ين_ريلاتيون` | `dbt.adapters.athena.impl.AthenaAdapter.get_columns_in_relation` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_جينيرات_بيثون_سوبميسيون_ريسبونس` | `dbt.adapters.athena.impl.AthenaAdapter.generate_python_submission_response` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_جينيرات_س_3_لوكاتيون` | `dbt.adapters.athena.impl.AthenaAdapter.generate_s3_location` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_جينيرات_فريد_تيمبوراري_تابل_سوفيكس` | `dbt.adapters.athena.impl.AthenaAdapter.generate_unique_temporary_table_suffix` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_سواب_تابل` | `dbt.adapters.athena.impl.AthenaAdapter.swap_table` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_شغّل_كويري_ويث_بارتيتيونس_حد_كاتشينج` | `dbt.adapters.athena.impl.AthenaAdapter.run_query_with_partitions_limit_catching` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_شغّل_وبيراتيون_ويث_بوتينتيال_مولتيبل_رونس` | `dbt.adapters.athena.impl.AthenaAdapter.run_operation_with_potential_multiple_runs` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_فاليد_سنابشوت_تارجيت` | `dbt.adapters.athena.impl.AthenaAdapter.valid_snapshot_target` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_فورمات_قسّم_مفاتيح` | `dbt.adapters.athena.impl.AthenaAdapter.format_partition_keys` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_فورمات_قيمة_فور_قسّم` | `dbt.adapters.athena.impl.AthenaAdapter.format_value_for_partition` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_فورمات_واحد_قسّم_مفتاح` | `dbt.adapters.athena.impl.AthenaAdapter.format_one_partition_key` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_قائمة_ريلاتيونس_ويثاوت_كاتشينج` | `dbt.adapters.athena.impl.AthenaAdapter.list_relations_without_caching` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_قائمة_ستشيماس` | `dbt.adapters.athena.impl.AthenaAdapter.list_schemas` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_كلين_وب_بارتيتيونس` | `dbt.adapters.athena.impl.AthenaAdapter.clean_up_partitions` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_كلين_وب_تابل` | `dbt.adapters.athena.impl.AthenaAdapter.clean_up_table` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_كوت` | `dbt.adapters.athena.impl.AthenaAdapter.quote` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_كوت_سيد_كولومن` | `dbt.adapters.athena.impl.AthenaAdapter.quote_seed_column` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_كونفيرت_تاريخ_ووقت_نوع` | `dbt.adapters.athena.impl.AthenaAdapter.convert_datetime_type` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_كونفيرت_رقم_نوع` | `dbt.adapters.athena.impl.AthenaAdapter.convert_number_type` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_كونفيرت_نص_نوع` | `dbt.adapters.athena.impl.AthenaAdapter.convert_text_type` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_مورمور_3_هاش` | `dbt.adapters.athena.impl.AthenaAdapter.murmur3_hash` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_هل_س_3_تابليس_داتاباس` | `dbt.adapters.athena.impl.AthenaAdapter.is_s3_tables_database` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_هل_قائمة` | `dbt.adapters.athena.impl.AthenaAdapter.is_list` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_هل_ورك_جمّع_اوتبوت_لوكاتيون_ينفورسيد` | `dbt.adapters.athena.impl.AthenaAdapter.is_work_group_output_location_enforced` | دالة |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_وبلود_سيد_إلى_س_3` | `dbt.adapters.athena.impl.AthenaAdapter.upload_seed_to_s3` | دالة |
| `مكتبة_ادابتيرس_اثينا_إعداد_افتراضي_SPARK_MAX_كونكورينت_DPUS` | `dbt.adapters.athena.config.DEFAULT_SPARK_MAX_CONCURRENT_DPUS` | ثابت |
| `مكتبة_ادابتيرس_اثينا_إعداد_افتراضي_SPARK_كورديناتور_DPU_SIZE` | `dbt.adapters.athena.config.DEFAULT_SPARK_COORDINATOR_DPU_SIZE` | ثابت |
| `مكتبة_ادابتيرس_اثينا_إعداد_افتراضي_SPARK_يكسيكوتور_DPU_SIZE` | `dbt.adapters.athena.config.DEFAULT_SPARK_EXECUTOR_DPU_SIZE` | ثابت |
| `مكتبة_ادابتيرس_اثينا_إعداد_افتراضي_بولينج_ينتيرفال` | `dbt.adapters.athena.config.DEFAULT_POLLING_INTERVAL` | ثابت |
| `مكتبة_ادابتيرس_اثينا_إعداد_افتراضي_كالكولاتيون_مهلة` | `dbt.adapters.athena.config.DEFAULT_CALCULATION_TIMEOUT` | ثابت |
| `مكتبة_ادابتيرس_اثينا_بيثون_سوبميسيونس_سوبميسيون_لانجواج` | `dbt.adapters.athena.python_submissions.SUBMISSION_LANGUAGE` | ثابت |
| `مكتبة_ادابتيرس_اثينا_سيسيون_افتراضي_ثريد_COUNT` | `dbt.adapters.athena.session.DEFAULT_THREAD_COUNT` | ثابت |
| `مكتبة_ادابتيرس_اثينا_سيسيون_سيسيون_IDLE_مهلة_MIN` | `dbt.adapters.athena.session.SESSION_IDLE_TIMEOUT_MIN` | ثابت |
| `مكتبة_ادابتيرس_اثينا_كونستانتس_GLUE_كاتالوج_TYPE` | `dbt.adapters.athena.constants.GLUE_CATALOG_TYPE` | ثابت |
| `مكتبة_ادابتيرس_اثينا_كونستانتس_HIVE_TABLE_فورمات` | `dbt.adapters.athena.constants.HIVE_TABLE_FORMAT` | ثابت |
| `مكتبة_ادابتيرس_اثينا_كونستانتس_INFO_ستشيما_كاتالوج_TYPE` | `dbt.adapters.athena.constants.INFO_SCHEMA_CATALOG_TYPE` | ثابت |
| `مكتبة_ادابتيرس_اثينا_كونستانتس_S3_تابليس_GLUE_كاتالوج_بريفيكس` | `dbt.adapters.athena.constants.S3_TABLES_GLUE_CATALOG_PREFIX` | ثابت |
| `مكتبة_ادابتيرس_اثينا_كونستانتس_S3_تابليس_كاتالوج_TYPE` | `dbt.adapters.athena.constants.S3_TABLES_CATALOG_TYPE` | ثابت |
| `مكتبة_ادابتيرس_اثينا_كونستانتس_افتراضي_RETRY_محاولات` | `dbt.adapters.athena.constants.DEFAULT_RETRY_ATTEMPTS` | ثابت |
| `مكتبة_ادابتيرس_اثينا_كونستانتس_افتراضي_SPARK_MAX_كونكورينت_DPUS` | `dbt.adapters.athena.constants.DEFAULT_SPARK_MAX_CONCURRENT_DPUS` | ثابت |
| `مكتبة_ادابتيرس_اثينا_كونستانتس_افتراضي_SPARK_كورديناتور_DPU_SIZE` | `dbt.adapters.athena.constants.DEFAULT_SPARK_COORDINATOR_DPU_SIZE` | ثابت |
| `مكتبة_ادابتيرس_اثينا_كونستانتس_افتراضي_SPARK_يكسيكوتور_DPU_SIZE` | `dbt.adapters.athena.constants.DEFAULT_SPARK_EXECUTOR_DPU_SIZE` | ثابت |
| `مكتبة_ادابتيرس_اثينا_كونستانتس_افتراضي_بولينج_ينتيرفال` | `dbt.adapters.athena.constants.DEFAULT_POLLING_INTERVAL` | ثابت |
| `مكتبة_ادابتيرس_اثينا_كونستانتس_افتراضي_ثريد_COUNT` | `dbt.adapters.athena.constants.DEFAULT_THREAD_COUNT` | ثابت |
| `مكتبة_ادابتيرس_اثينا_كونستانتس_افتراضي_كالكولاتيون_مهلة` | `dbt.adapters.athena.constants.DEFAULT_CALCULATION_TIMEOUT` | ثابت |
| `مكتبة_ادابتيرس_اثينا_كونستانتس_باركويت_FILE_فورمات` | `dbt.adapters.athena.constants.PARQUET_FILE_FORMAT` | ثابت |
| `مكتبة_ادابتيرس_اثينا_كونستانتس_سيسيون_IDLE_مهلة_MIN` | `dbt.adapters.athena.constants.SESSION_IDLE_TIMEOUT_MIN` | ثابت |
| `مكتبة_ادابتيرس_اثينا_كونستانتس_يسيبيرج_TABLE_فورمات` | `dbt.adapters.athena.constants.ICEBERG_TABLE_FORMAT` | ثابت |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كورسور_STATE_سوكسيديد` | `dbt.adapters.athena.connections.AthenaCursor.STATE_SUCCEEDED` | ثابت |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كورسور_STATE_فيليد` | `dbt.adapters.athena.connections.AthenaCursor.STATE_FAILED` | ثابت |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كورسور_STATE_كانسيليد` | `dbt.adapters.athena.connections.AthenaCursor.STATE_CANCELLED` | ثابت |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_اثينا_كونيكتيون_ماناجير_TYPE` | `dbt.adapters.athena.connections.AthenaConnectionManager.TYPE` | ثابت |
| `مكتبة_ادابتيرس_اثينا_كونيكتيونس_ليجاسي_اثينا_كونيكتيون_ماناجير_TYPE` | `dbt.adapters.athena.connections_legacy.AthenaConnectionManager.TYPE` | ثابت |
| `مكتبة_ادابتيرس_اثينا_يكسيبتيونس_اثينا_كويري_فيليد_خطأ_TYPE_يسيبيرج_ERROR` | `dbt.adapters.athena.exceptions.AthenaQueryFailedError.TYPE_ICEBERG_ERROR` | ثابت |
| `مكتبة_ادابتيرس_اثينا_يكسيبتيونس_اثينا_كويري_فيليد_خطأ_كاتيجوري_OTHER` | `dbt.adapters.athena.exceptions.AthenaQueryFailedError.CATEGORY_OTHER` | ثابت |
| `مكتبة_ادابتيرس_اثينا_يكسيبتيونس_اثينا_كويري_فيليد_خطأ_كاتيجوري_USER` | `dbt.adapters.athena.exceptions.AthenaQueryFailedError.CATEGORY_USER` | ثابت |
| `مكتبة_ادابتيرس_اثينا_يكسيبتيونس_اثينا_كويري_فيليد_خطأ_كاتيجوري_سيستيم` | `dbt.adapters.athena.exceptions.AthenaQueryFailedError.CATEGORY_SYSTEM` | ثابت |
| `مكتبة_ادابتيرس_اثينا_يمبل_GLUE_كاتالوج_TYPE` | `dbt.adapters.athena.impl.GLUE_CATALOG_TYPE` | ثابت |
| `مكتبة_ادابتيرس_اثينا_يمبل_HIVE_TABLE_فورمات` | `dbt.adapters.athena.impl.HIVE_TABLE_FORMAT` | ثابت |
| `مكتبة_ادابتيرس_اثينا_يمبل_S3_تابليس_GLUE_كاتالوج_بريفيكس` | `dbt.adapters.athena.impl.S3_TABLES_GLUE_CATALOG_PREFIX` | ثابت |
| `مكتبة_ادابتيرس_اثينا_يمبل_S3_تابليس_كاتالوج_TYPE` | `dbt.adapters.athena.impl.S3_TABLES_CATALOG_TYPE` | ثابت |
| `مكتبة_ادابتيرس_اثينا_يمبل_TYPE_تشيكينج` | `dbt.adapters.athena.impl.TYPE_CHECKING` | ثابت |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_BATCH_إنشاء_قسّم_API_LIMIT` | `dbt.adapters.athena.impl.AthenaAdapter.BATCH_CREATE_PARTITION_API_LIMIT` | ثابت |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_BATCH_احذف_S3_وبجيكتس_API_LIMIT` | `dbt.adapters.athena.impl.AthenaAdapter.BATCH_DELETE_S3_OBJECTS_API_LIMIT` | ثابت |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_BATCH_احذف_قسّم_API_LIMIT` | `dbt.adapters.athena.impl.AthenaAdapter.BATCH_DELETE_PARTITION_API_LIMIT` | ثابت |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_GET_بارتيتيونس_API_يكسبريسيون_MAX_طول` | `dbt.adapters.athena.impl.AthenaAdapter.GET_PARTITIONS_API_EXPRESSION_MAX_LENGTH` | ثابت |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_قسّم_بروسيسينج_CHUNK_SIZE` | `dbt.adapters.athena.impl.AthenaAdapter.PARTITION_PROCESSING_CHUNK_SIZE` | ثابت |
| `مكتبة_ادابتيرس_اثينا_يمبل_اثينا_ادابتير_ينتيجير_MAX_VALUE_32_BIT_سيجنيد` | `dbt.adapters.athena.impl.AthenaAdapter.INTEGER_MAX_VALUE_32_BIT_SIGNED` | ثابت |
| `مكتبة_ادابتيرس_اثينا_يمبل_يسيبيرج_TABLE_فورمات` | `dbt.adapters.athena.impl.ICEBERG_TABLE_FORMAT` | ثابت |
| `مكتبة_تضمين_اثينا_باكاج_PATH` | `dbt.include.athena.PACKAGE_PATH` | ثابت |
