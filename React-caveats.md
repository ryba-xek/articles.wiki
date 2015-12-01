# Острые места React.js

React — это, безусловно, прорывная технология, которая упрощает создание сложных интерфейсов, но как и любой абстракции, у нее есть и свои мелкие проблемки и особенности.

Я в своей практике столкнулся с четырьмя не очень очевидными вещами. Багами это назвать сложно — это просто особенности работы библиотеки.

## Момент первый — в 0.14 поменялся алгоритм, решающий перерисовывать ли root-элемент или нет.
Есть вот такой тонкий момент, не описанный в документации.
До версии 0.14 вызов `React.render()` всегда перерисовывал то, что в него передано.
Можно было сохранить ссылку на корневой элемент

```JSX
const element = <MyComponent />;
```
и каждый вызов `React.render(element)` перерисовывал приложение.

В 0.14 работа с props улучшена, и алгоритм стал «умнее». Теперь, если приходит тот же объект, проверяют соотвествие props и state уже отрисованному.

Иными словами, сохранив ссылку на элемент, нужно или менять его state, или делать копию, или делать setProps() перед отрисовкой.

```JSX
import React from "react";
import ReactDOM from "react-dom";

class MyComponent extends React.Component {

    render() {
        const date = Date.now();
        return <div>The time is {date}</div>;
    }
}

const app = document.getElementById("app");

const element = <MyComponent />;
const ref = ReactDOM.render(element, app);
ReactDOM.render(element, app);  //повторный вызов не запустит render()

ref.forceUpdate();  //а так запустит
```

Альтернативный вариант — всегда создавать новый элемент:

```JSX
const app = document.getElementById("app");

const ref = ReactDOM.render(<MyComponent />, app);
ReactDOM.render(<MyComponent />, app);
```

## Момент второй — если вы работаете с контролами, вызов ReactDOM.render() должен идти синхронно с событиями контрола.

Если вы используете <input>, <select> и т. п., то после обработки событий изменения данных в них вы должны синхронно делать ReactDOM.render().


```JSX
import {$} from "commonjs-zepto";
import React from "react";
import ReactDOM from "react-dom";


class MyComponent extends React.Component {

    handleChange(e) {
        let value = e.currentTarget.value;
        if (value !== "DEF") bizLogic(value);  //bizLogic не вызывает setState/ReactDOM.render/forceUpdate
    }

    render() {
        return <input type="text" value={this.props.value} onChange={this.handleChange.bind(this)} />;
    }
}

const app = document.getElementById("app");

describe("MyInput", function() {

    it("refuses to accept DEF", function() {
        var ref = ReactDOM.render(<MyComponent value="abc" />, app);
        var rootNode = ReactDOM.findDOMNode(ref);

        TestUtils.Simulate.change(rootNode, {currentTarget: {value: "DEF"}});  //а вот не сработает, TestUtils выставит настоящий currentTarget
        expect($(rootNode).val()).toEqual("abc");  //тест неверен, т.к. handleChange увидит настоящий <input value="abc"> в currentTarget

        $(rootNode).val("DEF");
        TestUtils.Simulate.change(rootNode);  //а так сработает, handleChange увидит <input value="DEF">
        // мало того, React после обработки события сам вернет обратно заданное значение "abc"
        expect($(rootNode).val()).toEqual("abc");  //тест неверен, т.к. setState/ReactDOM.render/forceUpdate не вызывались, value перезаписан React'ом
    });
});
```