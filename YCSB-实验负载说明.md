## 实验环境
- OS: Ubuntu 22.04
- vCPU: 4
- 内存: 20GiB
- 硬盘空间: 50GiB

## 实验组成

分为两组：

- 第一组实验：数据量小于内存 (5 个)
- 第二组实验：数据量大于内存 (6 个)

## 第一组实验

- `readheavy_10G`
	- 目标：测试读密集型场景，大部分访问集中在热点数据（Zipfian分布），模拟高缓存命中率。对应 YCSB Workload B 的变种
- `readonly_10G`
	- 目标: 测试纯读场景，热点数据访问，评估理想缓存条件下的读取性能。对应 YCSB Workload C
- `balanced_10G`
	- 目标：测试读写均衡场景，热点数据访问。对应 YCSB Workload A
- `updateheavy_10G`
	- 目标：测试写密集型（更新操作）场景，热点数据访问
- `readlatest_10G`
	- 模拟新产生的数据（或最近更新的）被频繁访问的场景，如用户状态更新、新闻流等。对应 YCSB Workload D

## 第二组实验

- `readheavy_40G`
	- 目标：测试读密集型场景，大部分访问集中在热点数据（Zipfian分布），模拟高缓存命中率。对应 YCSB Workload B 的变种
- `readonly_40G`
	- 目标: 测试纯读场景，热点数据访问，评估理想缓存条件下的读取性能。对应 YCSB Workload C
- `balanced_40G`
	- 目标：测试读写均衡场景，热点数据访问。对应 YCSB Workload A
- `updateheavy_40G`
	- 目标：测试写密集型（更新操作）场景，热点数据访问
- `readlatest_40G`
	- 模拟新产生的数据（或最近更新的）被频繁访问的场景，如用户状态更新、新闻流等。对应 YCSB Workload D
- `readheavy_40G_uniform`
	- 测试磁盘为瓶颈时的读密集型场景，但使用 Uniform 分布，模拟缓存命中率极低（冷缓存）的情况，这将极大地考验磁盘 I/O 性能


