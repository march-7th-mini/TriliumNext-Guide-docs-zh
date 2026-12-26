# 笔记 ID
虽然有些应用程序使用文件名来唯一标识笔记，但 Trilium 使用的是笔记 ID 的概念。

通常，笔记 ID 是一个 12 个字符长的字母数字序列（包括大小写字母），为每个新笔记随机生成。

笔记的 ID 可用于从其他应用程序打开该笔记，参见 <a class="reference-link" href="App%20links.md">应用链接</a>。

## 导入/导出如何影响笔记 ID

当笔记被导出时，其笔记 ID 会保留在导出的元数据中。然而，当它们被重新导入时，会为所有笔记生成新的笔记 ID。这也包括属于导入/导出过程的其他实体，例如<a class="reference-link" href="../Basic%20Concepts%20and%20Features/Notes/Attachments.md">附件</a>。

## 笔记冲突

由于笔记 ID 是固定宽度的随机生成数字，根据[鸽巢原理](https://en.wikipedia.org/wiki/Pigeonhole_principle)，新创建的笔记有可能与现有笔记具有相同的 ID。

由于笔记 ID 是字母数字且长度为 12，我们有 $62^{12}$ 个唯一 ID。然而，由于我们是随机生成它们，我们可以使用诸如 [Nano ID](https://alex7kom.github.io/nano-nanoid-cc/?alphabet=0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz&size=12&speed=1000&speedUnit=hour) 的冲突计算器来确定，我们需要每小时创建 1000 个笔记、持续 9 个世纪，才会有至少 1% 的笔记冲突概率。

因此，Trilium 不会针对潜在的笔记冲突采取任何明确的措施，这与其他使用唯一哈希的软件（如 [Git](https://stackoverflow.com/questions/10434326/hash-collision-in-git)）类似。如果理论上真的发生了冲突，最可能的情况是现有笔记将被新笔记替换。