
	var curry = function(fn){
		var _args = [];
		return function(){
			if(arguments.length ===0 ){
				return fn.apply( this, __args );

			}
			[].push.apply( _args , arguments);
			return arguments.callee
		}

	}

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