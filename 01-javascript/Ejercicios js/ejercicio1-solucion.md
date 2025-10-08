```js
//Declaración de variables
let nombre= "Adrián";
console.log(nombre);

const PI=3.1416;

let edad;
edad=20;

//Tipos de datos
let frase="Hola germán";
let numero="25.5";
let booleano=true;
let nulo=null;
let indefinido;

console.log(frase+ typeof frase);
console.log(numero+ typeof numero);
console.log(booleano+ typeof booleano);
console.log(nulo+ typeof nulo);
console.log(indefinido+ typeof indefinido);


let numeroString= String(frase);
let cadenaNumero= Number(numero);


//Objetos
let persona= {
    nombre:"Adrián",
    edad: 28,
    ciudad: "Oviedo",
};

console.log(persona.nombre);
console.log(edad);
console.log(ciudad);

console.log(persona["nombre"]);
console.log(persona["edad"]);
console.log(persona["ciudad"]);

persona.profesion="Soldador";
let{nombre2,edad2}= persona;
console.log(nombre2,edad2);



//Funciones
function saludar(nombre){
    return "Hola, " +nombre;
}

function suma(a,b){
 return "la suma es, "+(a+b);
}

const  multiplicar=(a,b)=>a*b;

function esMayorEdad(){
    if(edad >=18){
        return true;

    }else{
        return false;
    }
}

´´´



