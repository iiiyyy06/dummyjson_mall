# DummyJSON Mall API Test

## 一、项目简介

本项目是基于 Postman 的电商商品模块接口测试练习项目，测试对象为 DummyJSON Mall API。

项目主要覆盖商品模块的核心接口，包括服务可用性、商品列表、商品详情、商品搜索、分页查询、新增商品、更新商品、删除商品等场景。

通过本项目练习接口请求配置、环境变量管理、响应断言、集合批量运行、接口测试报告整理等内容。

## 二、测试范围

本次接口测试主要覆盖以下接口：

| 编号 | 接口名称 | 请求方式 | 请求路径 |
|---|---|---|---|
| API-01 | 测试服务是否可用 | GET | /test |
| API-02 | 获取商品列表 | GET | /products |
| API-03 | 获取商品详情 | GET | /products/{{product_id}} |
| API-04 | 搜索商品 | GET | /products/search?q=phone |
| API-05 | 分页查询商品 | GET | /products?limit=10&skip=10 |
| API-06 | 新增商品 | POST | /products/add |
| API-07 | 更新商品 | PUT | /products/{{product_id}} |
| API-08 | 删除商品 | DELETE | /products/{{product_id}} |

## 三、项目结构

```text
DummyJSON_Mall/
├── docs/
│   ├── 01_接口清单.md
│   ├── 02_接口测试用例.md
│   ├── 03_缺陷记录.md
│   └── 04_接口测试报告.md
├── postman/
│   ├── DummyJSON_Mall_API_Test.postman_collection.json
│   └── DummyJSON-Test.postman_environment.json
└── .gitignore
```


## 四、测试工具

- Postman
- Gitee
- Markdown

## 五、测试执行结果
本次使用 Postman Collection Runner 批量执行接口测试集合。
| 指标     |    结果 |
| ------ | ----: |
| 执行接口数  |     8 |
| 断言总数   |    37 |
| 通过断言数  |    37 |
| 失败断言数  |     0 |
| 错误数    |     0 |
| 平均响应时间 | 332ms |
| 通过率    |  100% |


## 六、主要校验点
校验接口状态码是否符合预期
校验响应体是否包含关键字段
校验商品列表、搜索、分页接口返回结构
校验商品详情接口返回 ID、title、price、category 等字段
校验新增商品接口返回的 title、price、category 是否正确
校验更新商品接口返回的修改字段是否正确
校验删除商品接口返回 isDeleted 和 deletedOn 字段


## 七、项目收获

通过本项目，完成了一个较完整的接口测试执行流程，包括接口清单整理、Postman 环境变量配置、接口请求创建、响应断言编写、Collection Runner 批量执行、测试结果统计和测试报告编写。

后续可继续扩展 Newman 命令行执行，并结合 Allure 生成接口测试报告。

## 八、Newman 命令行执行

本项目支持通过 Newman 在命令行执行 Postman Collection。

执行命令：

```bash
newman run postman/DummyJSON_Mall_API_Test.postman_collection.json \
-e postman/DummyJSON-Test.postman_environment.json
```

执行结果：
执行接口数：8
断言总数：37
失败数：0
执行结果：通过

## 九、Allure 报告生成
本项目已接入 Newman Allure Reporter，可通过 Newman 执行接口集合并生成 Allure 测试报告。
执行命令：
```bash
newman run postman/DummyJSON_Mall_API_Test.postman_collection.json \
-e postman/DummyJSON-Test.postman_environment.json \
-r cli,allure \
--reporter-allure-export allure-results
```
打开报告：
```bash
allure serve allure-results
```
报告结果：
测试用例数：8
通过率：100%
