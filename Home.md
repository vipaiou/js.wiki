`function int2byte(int){
   var binary = int.toString(2);
   var last8 = binary.substring(-8,8);
  
  var a = -1*Math.pow(2,7)*parseInt(last8.charAt(0),2);
  a += Math.pow(2,6)*parseInt(last8.charAt(1),2);
  a += Math.pow(2,5)*parseInt(last8.charAt(2),2);
  a += Math.pow(2,4)*parseInt(last8.charAt(3),2);
  a += Math.pow(2,3)*parseInt(last8.charAt(4),2);
  a += Math.pow(2,2)*parseInt(last8.charAt(5),2);
  a += Math.pow(2,1)*parseInt(last8.charAt(6),2);
  a += parseInt(last8.charAt(7),2);

  var flag = last8.charAt(0);
  if(flag=='1'){

  }
  
  console.log(last8);
  var i = parseInt(last8,2);
  console.log(i);
  return a;
}
int2byte(225)`

`function int2byte(int){
   var binary = int.toString(2);
   var last8 = binary.substring(-8,8);
  
  var a = -1*Math.pow(2,7)*parseInt(last8.charAt(0),2);
  a += Math.pow(2,6)*parseInt(last8.charAt(1),2);
  a += Math.pow(2,5)*parseInt(last8.charAt(2),2);
  a += Math.pow(2,4)*parseInt(last8.charAt(3),2);
  a += Math.pow(2,3)*parseInt(last8.charAt(4),2);
  a += Math.pow(2,2)*parseInt(last8.charAt(5),2);
  a += Math.pow(2,1)*parseInt(last8.charAt(6),2);
  a += parseInt(last8.charAt(7),2);
  console.log(a);
  var flag = last8.charAt(0);
  
  //console.log(flag)
  
  if(flag=='1'){

 // console.log(fan);
  //var i = parseInt(fan,2);
 // console.log(i);
    
  }
  ;
 // console.log(last8);
  var i = parseInt(last8,2);
  console.log(i);
}
int2byte(225)`