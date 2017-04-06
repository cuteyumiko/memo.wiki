	var multiply = (function () {  
	    var product = 1;  
	  
	    return function(num) {  
	        if(arguments.length == 0){  
	            var result = product;  
	            product = 1;  
	            return result;  
	        }  
	  
	        product *= num;  
	        return arguments.callee;  
	    }  
	})();  

//反柯立化 让任何对象拥有原生对象的方法  原生方法并不会检测上下文

	Function.prototype.uncurrying = function(){
		var  _this = this ;
		return function(){
			Function.prototype.apply.apply(_this,arguments)//error call会以逗号分隔的形式接受参数
		}
	}
	var push = Array.prototype.push.uncurrying();
	push( obj, ‘first’ );


	Function.prototype.uncurrying = function(){
		var  _this = this ;
		return function(){
			Function.prototype.call.apply(_this,arguments)
		}
	}