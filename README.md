# 杯测人员的身份隔离和解盲

杯测组织方保管身份关系、制样人和杯测安排。身份登记归组织方所有，评审工作台需要分别识别组织人员与各来源账号。 本地只读资料采用合成记录。

## 运行资料端

使用 Python 3.11 和标准库。在项目根目录可以运行以下命令。

```sh
python3 -m exchange list
python3 -m exchange read registry
python3 -m unittest discover -s tests -v
```

若要通过 HTTP 读取，运行 `python3 -m exchange serve`，在 `127.0.0.1:8765` 上访问 `GET /sources` 获取资料名称，`GET /sources/registry` 读取相应资料。命令和 HTTP 返回同一份 JSON。业务记录位于 `fixtures/`，测试检查资料格式和本机来源端的读取协议。

## 来源数据

每份资料都是 JSON 记录数组，日期时间采用 UTC。历史事实与到达时间分别记录时，字段含义见下文。演练中的人、机构、地块、凭据与回执均为合成。

- `registry` 里的账号在各登记方内唯一，`person` 为空代表登记方允许作为候选登记的账号暂未确认对应人员。已领表和已收表仍在台账里。
- `samples` 给出品系、制样人和制备批次，仅供组织方使用。 `panels` 的 `minimum` 以每份样品需要的独立评分数为单位，`reviewer` 是登记的解盲复核人，仍须按制样和身份关系核对相应资格。
- `seats` 记录分派与再分派。 `ballots` 来自轮次收卷台账，评分为百分制，`sheet` 是表号，旧表和新表的编号可以不同。 `release_register` 是先前已有的披露事实，`issued_to` 是正式发出时指定的接收人。
