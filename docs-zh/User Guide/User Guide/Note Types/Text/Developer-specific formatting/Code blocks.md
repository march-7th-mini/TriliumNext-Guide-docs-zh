# 代码块
<figure class="image image-style-align-center"><img style="aspect-ratio:873/261;" src="Code blocks_image.png" width="873" height="261"></figure>

代码块用于在<a class="reference-link" href="../../Text.md">文本</a>笔记中显示代码片段，支持语法高亮、代码折叠以及可选的显示行号。

它们适用于通常较小的代码片段。对于较大的文件（例如整个日志），请改用<a class="reference-link" href="../../Code.md">代码</a>笔记类型。

## 插入代码块

*   通过<a class="reference-link" href="../Formatting%20toolbar.md">格式工具栏</a>，找到 <span class="tn-icon cke cke-code-block"></span> 按钮。
    *   直接点击该图标会插入一个代码块，其语言为最近一次选择过的语言。如果这是第一次插入代码块，语言将为*纯文本*。
    *   点击图标旁边的箭头会显示一个包含可用语言的弹出菜单。
*   输入 ` ``` `（与 Markdown 中相同）。
    *   注意无法在此指定语言，因为会默认使用上次选择的语言。
*   粘贴从 Visual Studio Code 复制的多行代码。
    *   代码块会使用 Visual Studio Code 中该文件的语言。如果 Trilium 不认识该语言，则会从代码中检测一种语言。
    *   Visual Studio Code 主题的颜色会被移除。
    *   单行代码会变为行内代码，而不是代码块。
    *   在 Firefox 中，语言始终从代码中检测。Firefox 无法从 Visual Studio Code 读取语言。

## 退出代码块

*   方向键可以将光标从代码块的第一行和最后一行移出，进入周围的文本中。
*   要在代码块下方继续写段落，请将光标移到代码末尾并按三次 <kbd>Enter</kbd>。前两次按键会添加空行；第三次会移除这些空行并将光标移到代码块下方的新段落。
*   要在代码块上方插入段落，请将光标移到代码开头并按 <kbd>Enter</kbd>，这会添加一个空的首行。将光标上移到该行并再次按 <kbd>Enter</kbd>：该行被移除，光标移到代码块上方的新段落。
*   要将空的代码块变回段落，请按 <kbd>Backspace</kbd>。

## 交互

当光标位于代码块中时，其上方会显示一个工具栏：

*   第一个按钮显示代码块的语言。点击它会打开语言列表，可从中选择另一种语言。
*   <span class="tn-icon cke cke-trilium-copy"></span> *复制到剪贴板* 会复制整个代码。
*   <span class="tn-icon cke cke-three-vertical-dots"></span> *更多操作* 会打开一个包含此代码块设置的菜单：
    *   取消勾选*可编辑*可保护代码免受意外更改。
    *   *自动换行*、*行号*和*制表符宽度*会替换下文*更改外观*中描述的设置。
    *   *将内容重新缩进为*（位于*制表符宽度*子菜单中）会转换代码本身的缩进。
    *   在*大小*子菜单中，*完整*会显示整个代码，而*可调整大小*会将其显示在一个可调整大小的框中，代码可在其中滚动。
    *   从*位置*子菜单中，可将*可调整大小*的代码块放置在左侧或右侧，或让文本在其旁边环绕。更多信息请参见<a class="reference-link" href="../Include%20Note.md">包含笔记</a>中的*定位*。
    *   <span class="tn-icon bx bx-trash"></span> *删除块* 会从笔记中移除该代码块。

在<a class="reference-link" href="../../../Installation%20%26%20Setup/Mobile%20Frontend.md">移动端前端</a>上，代码块的工具栏还包含减少和增加所选行缩进的按钮，因为手机键盘没有 <kbd>Tab</kbd> 键。

在<a class="reference-link" href="../../../Basic%20Concepts%20and%20Features/Notes/Read-Only%20Notes.md">只读笔记</a>中，代码块角落的 <span class="tn-icon bx bx-copy"></span> 按钮会复制整个代码。

## 语法高亮

代码的颜色取决于代码块的语言。要更改语言，请点击代码块右上角的语言名称，或使用代码块工具栏中的第一个按钮。使用*纯文本*时没有语法高亮。

某些代码块没有语言，例如在早期版本的 Trilium 中创建为*自动检测*的代码块，或导入笔记中的代码块。当笔记被打开进行编辑时，Trilium 会检测此类代码块的语言并保存。语言只检测一次，因此在你更改之前会保持不变。如果没有语言与代码匹配，代码块会变为*纯文本*。

只会检测列表中的语言（参见下文*调整语言列表*）。

在打印时、在[共享页面](../../../Advanced%20Usage/Sharing.md)上、在<a class="reference-link" href="../../Markdown.md">Markdown</a>笔记中或在<a class="reference-link" href="../../../AI.md">AI</a>对话中，只有代码块的前 500 行或 50,000 个字符具有语法高亮。这些限制不可配置。

## 更改外观

可以在<a class="reference-link" href="../../../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → *文本笔记* → *代码块*中为所有代码块更改以下内容，其中会有一个示例显示结果：

*   配色方案。默认情况下，应用程序的浅色主题和深色主题各有一个。也可以通过选择*始终使用一个主题*来始终使用同一个。
*   *自动换行*，默认禁用。
*   *行号*，默认禁用。
*   *制表符宽度*。

这些设置也适用于<a class="reference-link" href="../../Markdown.md">Markdown</a>笔记和<a class="reference-link" href="../../../AI.md">AI</a>对话中的代码。配色方案不会同步，因此每台设备上可能不同。

## 调整语言列表

以下语言支持语法高亮：ABAP (SAP)、APL、ASN.1、Asterisk、Batch file (DOS)、Brainfuck、C、C#、C++、Clojure、ClojureScript、Closure Stylesheets (GSS)、CMake、Cobol、CoffeeScript、Common Lisp、CQL、Crystal、CSS、Cypher、Cython、D、Dart、diff、Dockerfile、DTD、Dylan、EBNF、ECL、edn、Eiffel、Elixir、Elm、Erlang、Esper、F#、Factor、FCL、Forth、Fortran、Gas、GDScript (Godot)、Gherkin、GitHub Flavored Markdown、Go、Groovy、Haskell、Haskell (Literate)、Haxe、HTML、HTTP、HXML、IDL、INI、Java、JavaScript、Jinja2、JSON、JSON-LD、JSX、Julia、Kotlin、LaTeX、LESS、LiveScript、Lua、MariaDB SQL、Markdown、Mathematica、mbox、mIRC、Modelica、MS SQL、mscgen、msgenny、MUMPS、MySQL、Nginx、Nim、Nix、NSIS、NTriples、Objective-C、OCaml、Octave、Oz、Pascal、PEG.js、Perl、PGP、PHP、Pig、PLSQL、PostgreSQL、PowerShell、Properties files、ProtoBuf、Pug、Puppet、Python、Q、R、RegEx、RPM Changes、RPM Spec、Ruby、Rust、SAS、Sass、Scala、Scheme、SCSS、Shell (bash)、Sieve、Smalltalk、Smarty、SML、Solr、SPARQL、Spreadsheet、SQL、SQLite、SQLite (Trilium)、Squirrel、sTeX、Stylus、Swift、SystemVerilog、Tcl、Terraform (HCL)、Textile、TiddlyWiki、Tiki wiki、TOML、Trilium Log、Trilium Search Query、troff、TTCN、TTCN\_CFG、Turtle、Twig、TypeScript、TypeScript-JSX、VB.NET、VBScript、Velocity、Verilog、VHDL、Vue.js Component、Web IDL、XML、XQuery、xu、Yacas、YAML、Z80。

代码块功能与<a class="reference-link" href="../../Code.md">代码</a>笔记类型共享语言列表。

可以通过前往<a class="reference-link" href="../../../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a> → *代码笔记* → *下拉菜单中可用的 MIME 类型*来调整支持的语言及其列出顺序。有关如何添加、移除和重新排序它们，请参见<a class="reference-link" href="../../Code.md">代码</a>。

注意，语言列表不会立即刷新，你需要手动[刷新应用程序](../../../Troubleshooting/Refreshing%20the%20application.md)。

## 文本替换与连字

<a class="reference-link" href="../Automatic%20replacements.md">自动替换</a>是文本笔记的一项功能，会将某些字符序列转换为另一种，其中一些会干扰编程文本，例如引号的转换。在代码块中，自动替换**不会生效**。自动替换唯一可能产生干扰的情况是文本在放入代码块之前被输入/粘贴。

另一项功能是*编程连字*，它只是一种显示效果，会将 `!=` 变为 `≠`，或将 `->` 变为 `→`。这些来自[字体](../../../Basic%20Concepts%20and%20Features/Themes/Personalizing%20the%20font.md)。底层文本实际上并未改变，复制出来得到的仍是 `!=` 和 `->`。

可以在<a class="reference-link" href="../../../Basic%20Concepts%20and%20Features/UI%20Elements/Options.md">选项</a>*→ 外观 → 字体 → 编程连字*中禁用连字。