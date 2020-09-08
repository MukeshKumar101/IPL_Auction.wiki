# Problem Statement:
     To create a form as a generic component
# Event-1: 
     onLoad
# Jobs to be done:
      Destructure the props.
      create a Form.
# Implementation plan:
## Destructure the props
1. In the render() method destructure props as field
## Create a Form
1. In render()
     * Map each **fieldConfig** in the field to a respective HTML element using **map()**
     * And Invoke **onFieldValue()** and pass **fieldConfig** as an argument to it
2. In onFieldValue(fieldConfig)
     * Get component from **fieldConfig**
     * Using component, set configuration from **fieldConfig** to a respective HTML element using switch case
     * And return that HTML element
     * Import **Input, DropDown, Button** component files
* If the component is **input**, then set configurations to input
## Sample fieldConfig for input component
``` javascript
<Input 
  id={fieldConfig.bindingKey}
  type={fieldConfig.type} 
  fieldName={fieldConfig.fieldName}
  disabled={fieldConfig.disabled ? "disabled": ""}
  onChange={(event) => {validateForm(event, fieldConfig)}}
  value={fieldConfig.value}
/>
```
      1.{error[fieldConfig.bindingKey]}
      2.The element will display an error message for each input's value
      3.Maintained error in the state for each input

* If the **component** is a **dropDown**, then set configurations to **dropDown** component
## Sample fieldConfig for dropDown component
``` javascript
<DropDown 
  option={fieldConfig.options}
  value={fieldConfig.value}
  onChange = {(event) => {validateForm(event, fieldConfig)}}
  id={fieldConfig.bindingKey}
  isPlaceholderHidden={fieldConfig.isPlaceholderHidden}
/>
```

* If the **component** is a **button**, then set configurations to **button** component
## Sample fieldConfig for dropDown component

``` javascript

<Button 
  name = {fieldConfig.name}
  disabled = {fieldConfig.disabled}
  className={fieldConfig.className}
  isPrimary={fieldConfig.isPrimary}
  onClickFunction= {fieldConfig.onClick}
/>
```
 
# Event-2:
    On Change

# Jobs to be Done:
      Get value
      Validate Value





