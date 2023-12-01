CSS selector is a pattern used to select the elements you want to style or to find the elements in HTML Web Page. 

## Types: 

### CSS Simple Selectors: 

Used for finding the elements based on simple attributes eg: id or class name 

--> CSS element Selector  

Syn: elementname 

eg: button 

--> CSS ID selector 

Syn: #<idvalue> 

eg: #firstname 

--> CSS class selector 

Syn: .<classname> 

eg: .gender 

--> CSS universal selector  

Syn: *<value> 

eg: *showme 

### CSS Attribute Selectors: 

used for finding the elements based on attributes and attribute values 

--> using Attribute Name 

Syn: [attributename] 

eg: button[placeholder] 

--> using Attribute Value 

Syn: [attributename = ‘attribute-value’] 

eg: button[placeholder = ‘firstname’] 

--> using Attribute Value – Partial text – Whole/full word 

Syn: tagname[attributename ~ = ‘word’] 

eg: button[placeholder ~= ‘question’]  

--> using Attribute Value – Partial text – text 

Syn: tagname[attributename * = ‘word’] 

eg:  button[placeholder *= ‘ques’] 

--> using Attribute Value – Starts-with – Whole/full word 

Syn: tagname[attributename |= ‘word’] 

eg: button[placeholder |= ‘question’] 

--> using Attribute Value – Starts-with – Text 

Syn: tagname[attributename ^= ‘word’] 

eg: button[placeholder ^= ‘que’] 

--> using Attribute Value – Ends-with – Text 

Syn: tagname[attributename $= ‘text’] 

eg: button[placeholder $= ‘tion’] 

 

### CSS Combinator Selectors: 

Used for defining the relationship between elements in the html Webpage. 4 majorly used combinator selectors. In CSS, we can traverse only downward direction. But I can’t traverse in an upward direction. 

Descendant Selector 

Child 

Adjacent Sibling Selector 

General Sibling Selector 

Descendant Selector: 

	Using space we will identify descendant element from current element 

	Eg: .container select 

Child: 

	Using > symbol we will identify child element of current element 

	Eg: .container>select 

Adjacent Sibling Selector: 

	Using + symbol we will identify adjacent sibling 

	Eg: .container+select 

General Sibling Selector: 

	Using ~ symbol we will identify general siblings 

	Eg: .container~Select 

 

 

### CSS Conditions: 

To identify a unique web element sometimes we need to use multiple CSS selectors using conditions(and/or/not) 

Eg for AND condition: input[class=’select’][type=’major’] no extra symbols are used 

Eg for OR condition:   input[class=’select’],[type=’major’] comma is used between elements 

Eg for NOT condition: input.button:not(type=’xbutton’] not is used before the element 

 

### CSS Pseudo classes: 

To identify a unique web element, we have Pseudo classes, commonly used Pseudo classes are as below first-child 

Last-child 

Nth-child 

First-of-type 

Last-of-type 

Nth-of-type 

All these Pseudo classes are based on index 

 

 

Eg for first-child: div.class:first-child 

Eg for last-child: button:last-child 

Eg for nth child: button:nth-child(3) 

Eg for first-of-type: .container>br:first-of-type 

Eg for last-of-type: .container>br:last-of-type 

Eg for nth-of-type: .container>br:nth-of-type(4) 

 