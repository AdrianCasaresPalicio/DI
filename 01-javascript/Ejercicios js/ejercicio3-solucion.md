
```js

//1. Exportar e importar constantes

// archivo constantes.js
export const NOMBRE_APP="MI_APLICACION";
export const VERSION="1.0.0"
export const AUTOR="Adrián Casares"

//archivo app.js
import { NOMBRE_APP,AUTOR,VERSION } from "./constantes";
console.log("nombre de la app " +NOMBRE_APP);
console.log("Autor " +AUTOR);
console.log("version de la aplicacion " +VERSION);


//2. Funciones matemáticas

//archivo operaciones.js
//exportar funciones

    export function sumar ( num1,num2){
    return num1+num2
}

export function restar (num1,num2){
    return num1 - num2
}

export function multiplicar (num1,num2){
        return num1*num2
}


export function dividir (num1,num2){
    return num1/num2
}


//archivo main.js
//funciones de operaciones importadas

import { sumar,restar,multiplicar,dividir } from "./operaciones.js";

    console.log(sumar(5,60))
    console.log(restar(50,8))
    console.log(multiplicar(5,7))
    console.log(dividir(40,2))



//3. Exportación por defecto

//archivo saludos.js
//exportar funcion
export default  function saludar(nombre){
    return "Hola " +nombre
}




//archivo index.js
//importar funcion de saludo
import saludar from "./saludos.js";

console.log(saludar("Adrián"))



//4. Combinar exportaciones

//archivo utils.js
//exportar constante y funciones
export const APP_NAME="Mi_Aplicacion";

export function mayusculas(cadena){
    return cadena.toUpperCase();
}

export default function primerElemento(cadenas){
    return cadenas[0];
}


//archivo app.js
//importar todo
import primerElemento,{mayusculas,APP_NAME} from "./utils.js";




//5. Importar con alias

//archivo matematicas.js
export function areaCirculo(radio){
    return Math.PI*Math.pow(radio,2)
}

export function areaCuadrado(lado){
    return Math.pow(lado,2)
}

//archivo main.js

import { areaCirculo as circulo,areaCuadrado as cuadrado } from "./matematicas.js";
    
    let radio=5;
    let lado=4;
    
    console.log("El area del circulo es: " +areaCirculo(radio))
    console.log("El area del cuadrado es : " +areaCuadrado(lado))



//6. Importar todo con * as

//archivo personas.js
export const nombre1="Adrián";
export const nombre2="Paco";
export const nombre3="Alonso";
export const nombre4="Felipe";


//archivo main.js
    import  * as nombres  from "./personas.js";


´´´