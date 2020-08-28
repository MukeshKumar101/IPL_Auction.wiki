## Problem Statement
    To create an outlined textbox as a generic component 
## Jobs to be Done:
     * Create a functional component 
     * It receives props from the parent component
     * The values are set in the Input tag and label
     * Prototypes are set to the input for checking the type
## Heading:
### Generic input component
* @param - props

* props contain id, type, value, disabled, onChange, checked, onCheckbox, fieldName, and placeholder

* sample props

        const input = [
          {
 	    type: 'text',
 	    value: 'System Environment',
 	    placeholder: " ",
            onChange: function 
         },

     	 {
 	  type: 'radio',
 	  value: '0' or '1',
          checked: function,
          onChange: function
          },

  	 {
 	    type: 'checkbox'
            onCheckbox: function,
            onChange: function
          }
* Sample usage
  `` `  <input```
          ```id={id}```
          ```type={type}```
          ```value={value}```
          ```checked={checked}```
          ```disabled={disabled}```
          ```placeholder={placeholder}```
          ```onChange={onChange}```
        ```/>```
        ```<label>{fieldName}</label>```