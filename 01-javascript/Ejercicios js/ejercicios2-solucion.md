```js
1.//Arrays
let personas=["Paco","Adrián","Alfonso","Ernest","Javi"]
personas.push("Rodrigo");
personas.shift();
personas.includes("Ernest");


let numeros=[4,1,9,3,7];
//ascendente
numeros.sort((a,b)=>a-b)
//descendente
numeros.sort((a,b)=>a-b)


2.//Desestructuración arrays
 let frutas=["manzana","pera","plátano","naranja"];
 const [fruta1,fruta2,...otrasFrutas]=frutas;
 
 let a=100;
 let b=200;

 [a,b]=[b,a];

 let color=



3.//recorrer arrays con un for

let numeros2=[[6,7,9,1,4]];

//for normal
for(let i=0;i<5;i++){
    console.log(numeros[i]);
}


//for of
for(num of numeros){
    console.log[numeros[]];
}


//for in
for(indice i in numeros){
    console.log(i,numeros[i])
}



let lenguajesP=["HTML","CSS","JavaScript","React"]
for(i=0;i<4;i++){
    console.log("Posición " +[i]+ " valor "+lenguajesP[i])
}

for(i=3,i>=0,i--)
console.log("Posición " +[i]+ " valor "+lenguajesP[i])



4.//Recorridos con forEach, filter y map

let nombres=["Ana", "Luis", "Marta", "Pedro"]

nombres.forEach(function(nombre) {
    console.log("Hola " +nombre);
});
 

let numeros3=[2, 4, 6, 8];
nombres.forEach(function(nombre) {
    console.log("El doble es " numeros3*2);
});
 

 let numeros4=[5, 12, 8, 130, 44]
let mayoresQue10=numeros.filter(num=>num>10);
console.log(mayoresQue10);

let nombres2= ["Ana", "Alberto", "Bea", "Carlos"];
let filtrarPorA=nombres2.filter(nombre=>nombre.startsWith);
console.log(filtrarPorA);


let edades=[15, 18, 21, 12, 30]
let mayoresedad=edades.filter(edad=>edad>=18);

const numeros=[1, 2, 3, 4, 5]
const numAlCuadrado=numeros.map(num=>num**2)

const precios=[10,20,30]
const preciosIva=preciosIva.map(precio=>precio*1.21)

const lenguajes=["html", "css", "javascript"]
const lenguajesMayus=lenguajesMayus.map(lenguaje=>lenguaje.toUpperCase());


const numeros5=[3, 8, 12, 5, 7, 20];
const pares=numeros5.filter(num=>num%2==0)
const numeros5Por10=numero25.map(num=>num*10)



let alumnos = [
  { nombre: "Ana", nota: 7 },
  { nombre: "Luis", nota: 4 },
  { nombre: "Marta", nota: 9 }
];

let alumnosAprobados=alumnosAprobados.filter(alumno=>alumno.nota>=5)
let nombresAlumnos=alumnos.map(alumno=>alumno.nombre)

alumnosAprobados.forEach(nombre => {
  console.log("Alumno aprobado: ${nombre}");
});

´´´