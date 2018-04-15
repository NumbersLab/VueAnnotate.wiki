# Exemple 
```js
$(document).ready(function(){
  var ClassName = new Vue({
    el: '#id',
    data: {
    bool: 'true',
    s: 'Hello World',
    obj: {country: 'France', population: 66000000}
  }
  methods:{
    foo:function () {
      return true;
    }
}
```
Become :
```ts
@VueClass()  
export default class ClassName extends Vue {  
  //Variable used in View + Init
  @VueVar(true)  
  bool: boolean;  
      
  @VueVar('Hello World')
  s:string;
        
  @VueVar({country: 'France', population: 66000000})  
  obj: { country: string, population: number };
		  
  constructor(container: string, vueDataConstructor: any = null) {  
    super(vueDataConstructor);
  }
    	
  //Function	  
  foo() {  
    return true;  
  }
}

let className = new ClassName('#id');
```