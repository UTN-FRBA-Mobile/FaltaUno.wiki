Para usar sliding tabs tipo Google Play. Primero hay que modificar el Gradle

https://github.com/codepath/android_guides/wiki/Design-Support-Library#setup
Nota: Lo siguiente se agrega en el modulo ej: build.gradle.faltauno 
ext {
  supportLibVersion = '25.2.0'  // variable that can be referenced to keep support libs consistent
}

El resto al Gradle de la app. 

Hay que hacerlo para que no de error de compilación cuando modificamos el layout. Ejemplo de sliding tabs:
https://github.com/codepath/android_guides/wiki/Google-Play-Style-Tabs-using-TabLayout

