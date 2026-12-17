(function(){
var WA="918700850847";
var f=document.getElementById("f"),e=document.getElementById("e"),d=document.getElementById("d");
var today=new Date(),pad=function(x){return String(x).padStart(2,"0")};
d.min=today.getFullYear()+"-"+pad(today.getMonth()+1)+"-"+pad(today.getDate());
f.addEventListener("submit",function(ev){
ev.preventDefault();
var n=document.getElementById("n").value.trim(),p=document.getElementById("p").value.trim(),
t=document.getElementById("t").value,dt=d.value,m=document.getElementById("m").value.trim();
if(!n){e.textContent="Apna naam likhein.";return}
if(p.replace(/\D/g,"").length<10){e.textContent="10 ankon ka phone number likhein.";return}
if(!dt){e.textContent="Baat karne ki date chunein.";return}
e.textContent="";
// Python server chalu ho to booking wahan save hogi. Na ho to bhi WhatsApp wala hissa chalega.
try{fetch("/api/book",{method:"POST",headers:{"Content-Type":"application/json"},body:JSON.stringify({name:n,phone:p,type:t,date:dt,message:m})}).catch(function(){})}catch(x){}
var parts=dt.split("-"),pretty=parts[2]+"/"+parts[1]+"/"+parts[0];
var text="Namaste! Main "+n+" bol raha/rahi hoon.\nMujhe "+t+" banwani hai.\nBaat ki date: "+pretty+"\nPhone: "+p+(m?"\nDetail: "+m:"");
document.getElementById("msg").textContent=text;
document.getElementById("wa").href="https://wa.me/"+WA+"?text="+encodeURIComponent(text);
f.style.display="none";
var done=document.getElementById("done");done.style.display="block";done.classList.add("show");done.focus();
});

document.getElementById("cp").addEventListener("click",function(){
var m=document.getElementById("cpm");
try{navigator.clipboard.writeText("8700850847@fam").then(function(){m.textContent="UPI ID copy ho gayi."},function(){m.textContent="Copy nahi hui. ID ko dabakar rakhein aur copy karein."})}
catch(x){m.textContent="Copy nahi hui. ID ko dabakar rakhein aur copy karein."}
});
})();
