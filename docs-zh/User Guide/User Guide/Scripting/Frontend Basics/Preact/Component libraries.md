# 组件库
利用<a class="reference-link" href="../../Common%20concepts/Script%20bundles.md">脚本包</a>的概念，可以创建供多个小组件或<a class="reference-link" href="../../../Note%20Types/Render%20Note.md">渲染笔记</a>共享的组件。

## 导出单个组件

这通常适用于大型组件。

以下是一个使用<a class="reference-link" href="../../../Note%20Types/Render%20Note.md">渲染笔记</a>的子层级示例：

*   _我的渲染笔记_  
    笔记类型：渲染笔记  
    将 `~renderNote` 链接到子笔记（_带子组件的渲染笔记_）
    *   _带子组件的渲染笔记_  
        类型：JSX
        
        ```jsx
        export default function() {
            return (
                <MyComponent name="Trilium" count={3} />
            );
        }
        ```
        
        *   _MyComponent_  
            类型：代码 / JSX
            
            ```jsx
            export default function MyComponent({ name, count }) {
                return <p>Hi {name}, you have {count} new notes.</p>;
            }
            ```

## 传递参数

参数以属性（props）的形式传递给组件，而不是作为函数参数。组件接收一个对象，每个属性对应一个特性，这就是为什么上面的示例使用 `{ name, count }` 对其进行解构。字符串可以用引号传递；任何其他值（数字、对象、函数）都放在花括号中。

> [!NOTE]
> 组件在渲染期间由 Preact 调用。将其作为常规函数调用，例如 `MyComponent("Trilium", 3)`，会将 `"Trilium"` 作为 props 对象传递，并且不会渲染任何内容。同样，组件必须直接返回 JSX，而不是 `Promise` 或 HTML 字符串。要显示异步加载的数据，请使用 `useState` 存储它，并在 `useEffect` 中加载它（参见<a class="reference-link" href="Hooks.md">钩子</a>）。

## 每个笔记多个组件

要导出多个组件，请在每个函数组件旁边使用 `export` 关键字。

以下是一个名为 `MyComponents` 的子笔记的样子：

```jsx
export function MyFirstComponent() {
    return <p>First</p>;
}

export function MySecondComponent() {
    return <p>Bar</p>;
}
```

然后在其父笔记中：

```jsx
const { MyFirstComponent, MySecondComponent } = MyComponents;

export default function() {
    return (
        <>
            <MyFirstComponent />
            <MySecondComponent />
        </>
    );
}
```

或者，也可以直接使用组件，而无需先将其赋值给 `const`：

```jsx
<MyComponents.MyFirstComponent />
<MyComponents.MySecondComponent />
```

两种形式传递 props 的方式相同，例如 `<MyComponents.MyFirstComponent title="Hello" />`。