# MySQL 事务实现原理

MySQL 事务的实现主要基于 **ACID** 特性，即原子性（Atomicity）、一致性（Consistency）、隔离性（Isolation）和持久性（Durability）。其中，InnoDB 存储引擎是支持事务的核心。

## 1. 原子性 (Atomicity)
**原理**：事务被视为不可分割的最小单元，要么全部成功，要么全部失败回滚。
**实现**：通过 **Undo Log（回滚日志）** 实现。
- 当事务对数据库进行修改时，InnoDB 会生成对应的 Undo Log。
- 如果事务执行失败或调用 `ROLLBACK`，系统利用 Undo Log 将数据恢复到事务开始前的状态。
- Undo Log 记录的是逻辑日志（例如，`INSERT` 对应 `DELETE`，`UPDATE` 对应反向 `UPDATE`）。

## 2. 持久性 (Durability)
**原理**：一旦事务提交，其所做的修改就是永久性的，即使系统崩溃也不会丢失。
**实现**：通过 **Redo Log（重做日志）** 实现。
- 修改数据时，先写 Redo Log，再修改内存中的 Buffer Pool（WAL - Write-Ahead Logging 机制）。
- 即使 MySQL 宕机，重启后也可以通过 Redo Log 恢复未刷盘的数据。
- Redo Log 包括内存中的日志缓冲（Log Buffer）和磁盘上的日志文件（Log File）。
- 此外，**Double Write Buffer（双写缓冲）** 用于防止页断裂（Partial Page Write），保证数据页的可靠性。

## 3. 隔离性 (Isolation)
**原理**：一个事务的执行不应受其他事务干扰。
**实现**：通过 **锁（Locks）** 和 **MVCC（多版本并发控制）** 实现。
- **锁机制**：
  - **行锁（Row Lock）**：锁定特定行，并发度高。
  - **表锁（Table Lock）**：锁定整张表。
  - **间隙锁（Gap Lock）** & **临键锁（Next-Key Lock）**：解决幻读问题。
- **MVCC (Multi-Version Concurrency Control)**：
  - 通过在每行记录后面保存两个隐藏列（创建版本号、删除版本号/回滚指针）来实现。
  - 配合 Read View（读视图），在“可重复读”（RR）和“读已提交”（RC）隔离级别下，实现非阻塞读。

## 4. 一致性 (Consistency)
**原理**：事务执行前后，数据库从一个一致性状态转换到另一个一致性状态，符合约束（如主键、外键约束）。
**实现**：
- 一致性是事务的最终目标。
- 原子性、隔离性、持久性都是为了保障一致性。
- 数据库层面的约束检查（如唯一性约束）和应用层的逻辑判断共同保证一致性。

## 总结
- **Undo Log** 保证原子性。
- **Redo Log** 保证持久性。
- **锁** 和 **MVCC** 保证隔离性。
- 以上三者共同保证 **一致性**。
