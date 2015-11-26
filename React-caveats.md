```JSX
import {$} from "commonjs-zepto";
import React from "react";
import ReactDOM from "react-dom";


class MyComponent extends React.Component {

    handleChange(e) {
        let value = e.currentTarget.value;
        if (value !== "DEF") bizLogic(value);  //не вызывает setState/ReactDOM.render/forceUpdate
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