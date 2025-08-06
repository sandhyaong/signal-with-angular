# SignalNewNg

This project was generated with [Angular CLI](https://github.com/angular/angular-cli) version 18.1.3.

## Development server

Run `ng serve` for a dev server. Navigate to `http://localhost:4200/`. The application will automatically reload if you change any of the source files.

## Code scaffolding

Run `ng generate component component-name` to generate a new component. You can also use `ng generate directive|pipe|service|class|guard|interface|enum|module`.

## Build

Run `ng build` to build the project. The build artifacts will be stored in the `dist/` directory.

## Running unit tests

Run `ng test` to execute the unit tests via [Karma](https://karma-runner.github.io).

## Running end-to-end tests

Run `ng e2e` to execute the end-to-end tests via a platform of your choice. To use this command, you need to first add a package that implements end-to-end testing capabilities.

## Further help

To get more help on the Angular CLI use `ng help` or go check out the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.

## ________________________________________________
## Signals are a reactive primitive used to represent values that change over time. Unlike traditional state management techniques, Signals notify observers automatically when their value changes.

## 1.Signal: A container for a reactive value. You can create signals using the signal() function. Signals automatically trigger updates when their value changes.
## import{signal} from '@angular/core';
## const count = signal(0);
## count(); //Get the value: 0
count.set(1); // Update the value
count.update(value=>value+1); //Increment: 2

## 2.Computed Signals: Derived from other signals. They automatically update when the dependencies change.
## import{computed} from '@angular/core';
const count = signal(1);
const doubleCount = computed(()=>count()*2);
console.log(doubleCount()); //2
count.set(3);
console.log(doubleCount()); //6

## 3.Effects: Execute side effects when signals change. Use the effect() function for tracking changes and responding to them.
## import{effect} from '@angular/core';
const count = signal(0);
effect(()=>{
    console.log(`Count changed to:${count()}`)
})
count.set(1); // Logs:Count changed to 1

## 4.Readonly Signals: Immutable signals that expose the value without allowing modifications.
## import {signal,readonly} from '@angular/core';
const count = signal(0);
const readonlyCount = readonly(count);
console.log(readonlyCount());
## _______________________________
## Angular Signals is a system that granularly tracks how and where your state is used throughout an application, allowing the framework to optimize rendering updates.
## A signal is a wrapper around a value that notifies interested consumers when that value changes. Signals can contain any value, from primitives to complex data structures.

## You read a signal's value by calling its getter function, which allows Angular to track where the signal is used.

## Signals may be either writable or read-only.
## Computed signals are both lazily evaluated and memoized
doubleCount's derivation function does not run to calculate its value until the first time you read doubleCount. The calculated value is then cached, and if you read doubleCount again, it will return the cached value without recalculating.
## __________________________________________________________________


