# 多路字节流的信用背压与断线继续

项目使用合成清册和本地端点观察。两份记录彼此独立，各自从相同初始清册开始。记录中的请求可以未获准。来源也可能在之后才报告真实效果。

## 资料

`examples/inventory.json` 保存已知端点和契约。`examples/shift.jsonl` 与 `examples/contrast.jsonl` 每行一个 JSON 对象。`at` 是观察进入值班端的相对秒数，同一秒内维持原顺序。`kind` 标明记录来源。业务生效时间以事件自己的版本、范围和观测为准。

连接额度和各流额度按字节计。offset 从零起，body 为 ASCII 合成字节。grant 是可随后消耗的接收信用。client_ack 的 through 是已收右边界。resume 提供旧会话和续取点。backend_effect 的 released 是取消后实际释放的承诺；write_applied 为后端真实变更。

## 浏览与检查

在仓库根目录使用 Python 3.11 标准库。

```sh
python3 read_sources.py examples/shift.jsonl
python3 read_sources.py examples/contrast.jsonl
python3 -m unittest discover -s tests -v
```

读取工具按原顺序显示观察。结尾的来源完整性检查只涉及清册和记录。`--kind` 可筛选类型。
