The project is an effort to use variables to load component. This can allow menu to load components to designated areas of the gui.  
It should then be possible to develop components independently and deploy for loading. Leading to component installation capability.
The initial codes are based on this article: https://blog.angularindepth.com/here-is-what-you-need-to-know-about-dynamic-components-in-angular-ac1e96167f9e
Ref repository: https://github.com/maximusk/Here-is-what-you-need-to-know-about-dynamic-components-in-Angular
### The article covers four areas shown below:
1. Factory Resolver
1. Loaded And Compiled
1. NgModuleLoader
1. On the fly

This project focuses on 'Loaded and Compled'
### Update: 13th May 2019:
The loading was successfully achieved but with tonnes of warnings shown at the tail of this post.
This project was created with the following:<br>
1. 'ng new dyncompload'
1. A folder was created dynload and source codes for dynamic contents were added.
1. app.modules.ts was updated accordingly as per the above
1. app.component.html was also updated for rendering  
1. The app worked after all the directory references were harmonised.
## Issues:
1. Even though a module is loading via variable, how can this be reloaded during runtime? The project uses ngAfterViewInit() to do the loading. Can it be invoked during runtime?
1. `System.import()` deprecation warning. `import()` was used as a substitute. `System.import()` or `import()` prefers string literals but could not use variables instead.
1. Following advise from here: https://stackoverflow.com/questions/47954655/dynamic-imports-in-es6-with-runtime-variables, we applied: `import(`../components/${res}`)` for variable and the process worked as expect...but with warnings.
Below is the complation log with the warnings:
`> dyncompload@0.0.0 start /Users/goremo/Documents/angular/dynamic component loading/dyncompload`
`> ng serve`

`** Angular Live Development Server is listening on localhost:4200, open your browser on http://localhost:4200/ **`
                                                                                                 
`Date: 2019-05-13T06:22:59.223Z`
`Hash: 38796ab4a74b62a85e8a`
`Time: 7850ms`
`chunk {es2015-polyfills} es2015-polyfills.js, es2015-polyfills.js.map (es2015-polyfills) 284 kB [initial] [rendered]`
`chunk {main} main.js, main.js.map (main) 83.2 kB [initial] [rendered]`
`chunk {polyfills} polyfills.js, polyfills.js.map (polyfills) 236 kB [initial] [rendered]`
`chunk {runtime} runtime.js, runtime.js.map (runtime) 6.08 kB [entry] [rendered]`
`chunk {styles} styles.js, styles.js.map (styles) 16.3 kB [initial] [rendered]`
`chunk {vendor} vendor.js, vendor.js.map (vendor) 3.77 MB [initial] [rendered]`

`WARNING in ./src/app/app.component.spec.ts`
`Module build failed (from ./node_modules/@ngtools/webpack/src/index.js):`
`Error: /Users/goremo/Documents/angular/dynamic component loading/dyncompload/src/app/app.component.spec.ts is missing from the TypeScript compilation. Please make sure it is in your tsconfig via the 'files' or 'include' property.`
    `at AngularCompilerPlugin.getCompiledFile (/Users/goremo/Documents/angular/dynamic component loading/dyncompload/node_modules/@ngtools/webpack/src/angular_compiler_plugin.js:752:23)`
    `at plugin.done.then (/Users/goremo/Documents/angular/dynamic component loading/dyncompload/node_modules/@ngtools/webpack/src/loader.js:41:31)`
    `at <anonymous>`
    `at process._tickCallback (internal/process/next_tick.js:188:7)`

`WARNING in ./src/app/dashboard/dashboard.component.spec.ts`
`Module build failed (from ./node_modules/@ngtools/webpack/src/index.js):`
`Error: /Users/goremo/Documents/angular/dynamic component loading/dyncompload/src/app/dashboard/dashboard.component.spec.ts is missing from the TypeScript compilation. Please make sure it is in your tsconfig via the 'files' or 'include' property.`
    `at AngularCompilerPlugin.getCompiledFile (/Users/goremo/Documents/angular/dynamic component loading/dyncompload/node_modules/@ngtools/webpack/src/angular_compiler_plugin.js:752:23)`
    `at plugin.done.then (/Users/goremo/Documents/angular/dynamic component loading/dyncompload/node_modules/@ngtools/webpack/src/loader.js:41:31)`
    `at <anonymous>`
    `at process._tickCallback (internal/process/next_tick.js:188:7)`

`WARNING in ./src/app/dynload/loaded-and-compiled/a.component.js.map 1:10`
`Module parse failed: Unexpected token (1:10)`
`You may need an appropriate loader to handle this file type.`
`> {"version":3,"file":"a.component.js","sourceRoot":"","sources":["a.component.ts"],"names":[],"mappings":";;;AAIA,sCAA2F;AAU3F;IAII,uBAAoB,SAAmB,EAAU,SAAmB;QAAhD,cAAS,GAAT,SAAS,CAAU;QAAU,cAAS,GAAT,SAAS,CAAU;QAChE,IAAI,CAAC,UAAU,GAAG,8BAA8B,CAAC;IACrD,CAAC;IAED,4DAA4D;IAC5D,uCAAe,GAAf;QAAA,iBAQC;QAPG,oDAAO,aAAW,KAAI,CAAC,UAAY,MAAE,IAAI,CAAC,UAAC,MAAM;YAC7C,KAAI,CAAC,SAAS,CAAC,kCAAkC,CAAC,MAAM,CAAC,aAAa,CAAC;iBAClE,IAAI,CAAC,UAAC,QAAQ;gBACX,IAAM,OAAO,GAAG,QAAQ,CAAC,kBAAkB,CAAC,CAAC,CAAC,CAAC;gBAC/C,KAAI,CAAC,UAAU,CAAC,eAAe,CAAC,OAAO,CAAC,CAAC;YAC7C,CAAC,CAAC,CAAA;QACV,CAAC,CAAC,CAAA;IACN,CAAC;IAhB4C;QAA5C,gBAAS,CAAC,IAAI,EAAE,EAAE,IAAI,EAAE,uBAAgB,EAAE,CAAC;0CAAa,uBAAgB;qDAAC;IADjE,aAAa;QANzB,gBAAS,CAAC;YAEP,QAAQ,EAAE,iBAAiB;YAC3B,QAAQ,EAAE,2EAA2E;SACxF,CAAC;iDAMiC,eAAQ,EAAqB,eAAQ;OAJ3D,aAAa,CAkBzB;IAAD,oBAAC;CAAA,AAlBD,IAkBC;AAlBY,sCAAa","sourcesContent":["declare var module: {\n    id: string;\n}\n\nimport { Compiler, Component, Injector, ViewChild, ViewContainerRef } from \"@angular/core\";\n\ndeclare const System;\n\n@Component({\n    moduleId: module.id,\n    selector: 'lac-a-component',\n    template: 'I am _A component that inserts dynamic B component below: <div #vc></div>'\n})\n\nexport class LACAComponent {\n    @ViewChild('vc', { read: ViewContainerRef }) _container: ViewContainerRef;\n    currentMod;\n\n    constructor(private _compiler: Compiler, private _injector: Injector) {\n        this.currentMod = 'dashboard/lac-lazy.module.js';\n    }\n\n    // 'src/app/dynload/loaded-and-compiled/lac-lazyC.module.js'\n    ngAfterViewInit() {\n        import(`src/app/${this.currentMod}`).then((module) => {\n            this._compiler.compileModuleAndAllComponentsAsync(module.LACLazyModule)\n                .then((compiled) => {\n                    const factory = compiled.componentFactories[0];\n                    this._container.createComponent(factory);\n                })\n        })\n    }\n}\n"]}`

`WARNING in ./src/app/dynload/factory-resolver/a.component.js.map 1:10`
`Module parse failed: Unexpected token (1:10)`
`You may need an appropriate loader to handle this file type.`
`> {"version":3,"file":"a.component.js","sourceRoot":"","sources":["a.component.ts"],"names":[],"mappings":";;;AAIA,sCAAiG;AACjG,6CAA6C;AAQ7C;IAGI,sBAAoB,SAAmC;QAAnC,cAAS,GAAT,SAAS,CAA0B;IAEvD,CAAC;IAED,sCAAe,GAAf;QACI,IAAM,UAAU,GAAG,IAAI,CAAC,SAAS,CAAC,uBAAuB,CAAC,0BAAY,CAAC,CAAC;QACxE,IAAI,CAAC,UAAU,CAAC,eAAe,CAAC,UAAU,CAAC,CAAC;IAChD,CAAC;IAT4C;QAA5C,gBAAS,CAAC,IAAI,EAAE,EAAE,IAAI,EAAE,uBAAgB,EAAE,CAAC;0CAAa,uBAAgB;oDAAC;IADjE,YAAY;QANxB,gBAAS,CAAC;YAEP,QAAQ,EAAE,gBAAgB;YAC1B,QAAQ,EAAE,0EAA0E;SACvF,CAAC;iDAKiC,+BAAwB;OAH9C,YAAY,CAWxB;IAAD,mBAAC;CAAA,AAXD,IAWC;AAXY,oCAAY","sourcesContent":["declare var module: {\n    id: string;\n}\n\nimport { Component, ComponentFactoryResolver, ViewChild, ViewContainerRef } from \"@angular/core\";\nimport { FRBComponent } from \"./b.component\";\n\n@Component({\n    moduleId: module.id,\n    selector: 'fr-a-component',\n    template: 'I am A component that inserts dynamic B component below: <div #vc></div>'\n})\n\nexport class FRAComponent {\n    @ViewChild('vc', { read: ViewContainerRef }) _container: ViewContainerRef;\n\n    constructor(private _resolver: ComponentFactoryResolver) {\n\n    }\n\n    ngAfterViewInit() {\n        const cmpFactory = this._resolver.resolveComponentFactory(FRBComponent);\n        this._container.createComponent(cmpFactory);\n    }\n}"]}`

`WARNING in ./src/app/dynload/on-the-fly/a.component.js.map 1:10`
`Module parse failed: Unexpected token (1:10)`
`You may need an appropriate loader to handle this file type.`
`> {"version":3,"file":"a.component.js","sourceRoot":"","sources":["a.component.ts"],"names":[],"mappings":";;;AAIA,sCAAkH;AAQlH;IAGI,uBAAoB,SAAmB,EAC3B,SAAmB,EACnB,EAAoB;QAFZ,cAAS,GAAT,SAAS,CAAU;QAC3B,cAAS,GAAT,SAAS,CAAU;QACnB,OAAE,GAAF,EAAE,CAAkB;IAChC,CAAC;IAED,uCAAe,GAAf;QAAA,iBAeC;QAdG,IAAM,QAAQ,GAAG,4BAA4B,CAAC;QAE9C,IAAM,MAAM,GAAG,gBAAS,CAAC,EAAE,QAAQ,EAAE,QAAQ,EAAE,CAAC;YAAC;YACjD,CAAC;YAAD,cAAC;QAAD,CAAC,AADgD,IAC/C,CAAC;QACH,IAAM,SAAS,GAAG,eAAQ,CAAC,EAAE,YAAY,EAAE,CAAC,MAAM,CAAC,EAAE,CAAC;YAAC;YACvD,CAAC;YAAD,cAAC;QAAD,CAAC,AADsD,IACrD,CAAC;QAEH,IAAI,CAAC,SAAS,CAAC,kCAAkC,CAAC,SAAS,CAAC;aACvD,IAAI,CAAC,UAAC,SAAS;YACZ,IAAM,CAAC,GAAG,SAAS,CAAC,kBAAkB,CAAC,CAAC,CAAC,CAAC;YAC1C,IAAM,MAAM,GAAG,CAAC,CAAC,MAAM,CAAC,KAAI,CAAC,SAAS,EAAE,EAAE,EAAE,IAAI,EAAE,KAAI,CAAC,EAAE,CAAC,CAAC;YAC3D,MAAM,CAAC,QAAQ,CAAC,IAAI,GAAG,aAAa,CAAC;YACrC,KAAI,CAAC,UAAU,CAAC,MAAM,CAAC,MAAM,CAAC,QAAQ,CAAC,CAAC;QAC5C,CAAC,CAAC,CAAA;IACV,CAAC;IAtB4C;QAA5C,gBAAS,CAAC,IAAI,EAAE,EAAE,IAAI,EAAE,uBAAgB,EAAE,CAAC;0CAAa,uBAAgB;qDAAC;IADjE,aAAa;QANzB,gBAAS,CAAC;YAEP,QAAQ,EAAE,iBAAiB;YAC3B,QAAQ,EAAE,0EAA0E;SACvF,CAAC;iDAKiC,eAAQ;YAChB,eAAQ;YACf,kBAAW;OALlB,aAAa,CAwBzB;IAAD,oBAAC;CAAA,AAxBD,IAwBC;AAxBY,sCAAa","sourcesContent":["declare var module: {\n    id: string;\n}\n\nimport { Compiler, Component, Injector, NgModule, NgModuleRef, ViewChild, ViewContainerRef } from \"@angular/core\";\n\n@Component({\n    moduleId: module.id,\n    selector: 'otf-a-component',\n    template: 'I am A component that inserts dynamic B component below: <div #vc></div>'\n})\n\nexport class OTFAComponent {\n    @ViewChild('vc', { read: ViewContainerRef }) _container: ViewContainerRef;\n\n    constructor(private _compiler: Compiler,\n        private _injector: Injector,\n        private _m: NgModuleRef<any>) {\n    }\n\n    ngAfterViewInit() {\n        const template = '<span>I am {{name}}</span>';\n\n        const tmpCmp = Component({ template: template })(class {\n        });\n        const tmpModule = NgModule({ declarations: [tmpCmp] })(class {\n        });\n\n        this._compiler.compileModuleAndAllComponentsAsync(tmpModule)\n            .then((factories) => {\n                const f = factories.componentFactories[0];\n                const cmpRef = f.create(this._injector, [], null, this._m);\n                cmpRef.instance.name = 'B component';\n                this._container.insert(cmpRef.hostView);\n            })\n    }\n}"]}`

`WARNING in ./src/app/dynload/ng-module-loader/a.component.js.map 1:10`
`Module parse failed: Unexpected token (1:10)`
`You may need an appropriate loader to handle this file type.`
`> {"version":3,"file":"a.component.js","sourceRoot":"","sources":["a.component.ts"],"names":[],"mappings":";;;AAIA,sCAGuB;AACvB,6CAA4C;AAc5C;IAGI,uBAAoB,SAAmB,EAAU,MAA6B;QAA1D,cAAS,GAAT,SAAS,CAAU;QAAU,WAAM,GAAN,MAAM,CAAuB;IAE9E,CAAC;IAED,uCAAe,GAAf;QAAA,iBAOC;QANG,IAAI,CAAC,MAAM,CAAC,IAAI,CAAC,uDAAuD,CAAC,CAAC,IAAI,CAAC,UAAC,OAAO;YACnF,IAAM,MAAM,GAAG,OAAO,CAAC,MAAM,CAAC,KAAI,CAAC,SAAS,CAAC,CAAC;YAC9C,IAAM,QAAQ,GAAG,MAAM,CAAC,wBAAwB,CAAC;YACjD,IAAM,UAAU,GAAG,QAAQ,CAAC,uBAAuB,CAAC,2BAAa,CAAC,CAAC;YACnE,KAAI,CAAC,UAAU,CAAC,eAAe,CAAC,UAAU,CAAC,CAAC;QAChD,CAAC,CAAC,CAAC;IACP,CAAC;IAb0C;QAA1C,gBAAS,CAAC,IAAI,EAAE,EAAC,IAAI,EAAE,uBAAgB,EAAC,CAAC;0CAAa,uBAAgB;qDAAC;IAD/D,aAAa;QAZzB,gBAAS,CAAC;YAEP,QAAQ,EAAE,iBAAiB;YAC3B,SAAS,EAAE;gBACP;oBACI,OAAO,EAAE,4BAAqB;oBAC9B,QAAQ,EAAE,6BAAsB;iBACnC;aACJ;YACD,QAAQ,EAAE,0EAA0E;SACvF,CAAC;iDAKiC,eAAQ,EAAkB,4BAAqB;OAHrE,aAAa,CAezB;IAAD,oBAAC;CAAA,AAfD,IAeC;AAfY,sCAAa","sourcesContent":["declare var module: {\n    id: string;\n}\n\nimport {\n    Component, Injector, NgModuleFactoryLoader, SystemJsNgModuleLoader, ViewChild,\n    ViewContainerRef\n} from \"@angular/core\";\nimport {NMLBComponent} from \"./b.component\";\n\n@Component({\n    moduleId: module.id,\n    selector: 'nml-a-component',\n    providers: [\n        {\n            provide: NgModuleFactoryLoader,\n            useClass: SystemJsNgModuleLoader\n        }\n    ],\n    template: 'I am A component that inserts dynamic B component below: <div #vc></div>'\n})\n\nexport class NMLAComponent {\n    @ViewChild('vc', {read: ViewContainerRef}) _container: ViewContainerRef;\n\n    constructor(private _injector: Injector, private loader: NgModuleFactoryLoader) {\n\n    }\n\n    ngAfterViewInit() {\n        this.loader.load('app/ng-module-loader/nml-lazy.module.js#NMLLazyModule').then((factory) => {\n            const module = factory.create(this._injector);\n            const resolver = module.componentFactoryResolver;\n            const cmpFactory = resolver.resolveComponentFactory(NMLBComponent);\n            this._container.createComponent(cmpFactory);\n        });\n    }\n}"]}`

`WARNING in ./src/app/dynload/factory-resolver/b.component.js.map 1:10`
`Module parse failed: Unexpected token (1:10)`
`You may need an appropriate loader to handle this file type.`
`> {"version":3,"file":"b.component.js","sourceRoot":"","sources":["b.component.ts"],"names":[],"mappings":";;;AAIA,sCAAwC;AAQxC;IACI;IAEA,CAAC;IAHQ,YAAY;QANxB,gBAAS,CAAC;YAEP,QAAQ,EAAE,gBAAgB;YAC1B,QAAQ,EAAE,+BAA+B;SAC5C,CAAC;;OAEW,YAAY,CAIxB;IAAD,mBAAC;CAAA,AAJD,IAIC;AAJY,oCAAY","sourcesContent":["declare var module: {\n    id: string;\n}\n\nimport {Component} from \"@angular/core\";\n\n@Component({\n    moduleId: module.id,\n    selector: 'fr-b-component',\n    template: '<span>I am B component</span>'\n})\n\nexport class FRBComponent {\n    constructor() {\n\n    }\n}"]}`

`WARNING in ./src/app/dynload/loaded-and-compiled/b.component.js.map 1:10`
`Module parse failed: Unexpected token (1:10)`
`You may need an appropriate loader to handle this file type.`
`> {"version":3,"file":"b.component.js","sourceRoot":"","sources":["b.component.ts"],"names":[],"mappings":";;;AAIA,sCAAwC;AAQxC;IACI;IAEA,CAAC;IAHQ,aAAa;QANzB,gBAAS,CAAC;YAEP,QAAQ,EAAE,iBAAiB;YAC3B,QAAQ,EAAE,+BAA+B;SAC5C,CAAC;;OAEW,aAAa,CAIzB;IAAD,oBAAC;CAAA,AAJD,IAIC;AAJY,sCAAa","sourcesContent":["declare var module: {\n    id: string;\n}\n\nimport {Component} from \"@angular/core\";\n\n@Component({\n    moduleId: module.id,\n    selector: 'lac-b-component',\n    template: '<span>I am B component</span>'\n})\n\nexport class LACBComponent {\n    constructor() {\n\n    }\n}"]}`

`WARNING in ./src/app/dynload/ng-module-loader/b.component.js.map 1:10`
`Module parse failed: Unexpected token (1:10)`
`You may need an appropriate loader to handle this file type.`
`> {"version":3,"file":"b.component.js","sourceRoot":"","sources":["b.component.ts"],"names":[],"mappings":";;;AAIA,sCAAwC;AAQxC;IACI;IAEA,CAAC;IAHQ,aAAa;QANzB,gBAAS,CAAC;YAEP,QAAQ,EAAE,iBAAiB;YAC3B,QAAQ,EAAE,+BAA+B;SAC5C,CAAC;;OAEW,aAAa,CAIzB;IAAD,oBAAC;CAAA,AAJD,IAIC;AAJY,sCAAa","sourcesContent":["declare var module: {\n    id: string;\n}\n\nimport {Component} from \"@angular/core\";\n\n@Component({\n    moduleId: module.id,\n    selector: 'nml-b-component',\n    template: '<span>I am B component</span>'\n})\n\nexport class NMLBComponent {\n    constructor() {\n\n    }\n}"]}`

`WARNING in ./src/app/dynload/factory-resolver/fr.module.js.map 1:10`
`Module parse failed: Unexpected token (1:10)`
`You may need an appropriate loader to handle this file type.`
`> {"version":3,"file":"fr.module.js","sourceRoot":"","sources":["fr.module.ts"],"names":[],"mappings":";;;AAAA,sCAAuC;AACvC,6CAA2C;AAC3C,6CAA2C;AAQ3C;IAAA;IAEA,CAAC;IAFY,QAAQ;QANpB,eAAQ,CAAC;YACN,YAAY,EAAE,CAAC,0BAAY,EAAE,0BAAY,CAAC;YAC1C,eAAe,EAAE,CAAC,0BAAY,EAAE,0BAAY,CAAC;YAC7C,OAAO,EAAE,CAAC,0BAAY,EAAE,0BAAY,CAAC;SACxC,CAAC;OAEW,QAAQ,CAEpB;IAAD,eAAC;CAAA,AAFD,IAEC;AAFY,4BAAQ","sourcesContent":["import {NgModule} from \"@angular/core\";\nimport {FRAComponent} from \"./a.component\";\nimport {FRBComponent} from \"./b.component\";\n\n@NgModule({\n    declarations: [FRAComponent, FRBComponent],\n    entryComponents: [FRAComponent, FRBComponent],\n    exports: [FRAComponent, FRBComponent]\n})\n\nexport class FRModule {\n\n}"]}`

`WARNING in ./src/app/dynload/loaded-and-compiled/lac-lazy.module.js.map 1:10`
`Module parse failed: Unexpected token (1:10)`
`You may need an appropriate loader to handle this file type.`
`> {"version":3,"file":"lac-lazy.module.js","sourceRoot":"","sources":["lac-lazy.module.ts"],"names":[],"mappings":";;;AAAA,sCAAuC;AACvC,6CAA4C;AAM5C;IAAA;IAEA,CAAC;IAFY,aAAa;QAJzB,eAAQ,CAAC;YACN,YAAY,EAAE,CAAC,2BAAa,CAAC;SAChC,CAAC;OAEW,aAAa,CAEzB;IAAD,oBAAC;CAAA,AAFD,IAEC;AAFY,sCAAa","sourcesContent":["import {NgModule} from '@angular/core';\nimport {LACBComponent} from './b.component';\n\n@NgModule({\n    declarations: [LACBComponent]\n})\n\nexport class LACLazyModule {\n\n}"]}`

`WARNING in ./src/app/dashboard/lac-lazy.module.js.map 1:10`
`Module parse failed: Unexpected token (1:10)`
`You may need an appropriate loader to handle this file type.`
`> {"version":3,"file":"lac-lazy.module.js","sourceRoot":"","sources":["lac-lazy.module.ts"],"names":[],"mappings":";;;AAAA,sCAAuC;AACvC,6DAAyD;AAMzD;IAAA;IAEA,CAAC;IAFY,aAAa;QAJzB,eAAQ,CAAC;YACN,YAAY,EAAE,CAAC,wCAAkB,CAAC;SACrC,CAAC;OAEW,aAAa,CAEzB;IAAD,oBAAC;CAAA,AAFD,IAEC;AAFY,sCAAa","sourcesContent":["import {NgModule} from '@angular/core';\nimport {DashboardComponent} from './dashboard.component';\n\n@NgModule({\n    declarations: [DashboardComponent]\n})\n\nexport class LACLazyModule {\n\n}"]}`

`WARNING in ./src/app/dynload/loaded-and-compiled/lac.module.js.map 1:10`
`Module parse failed: Unexpected token (1:10)`
`You may need an appropriate loader to handle this file type.`
`> {"version":3,"file":"lac.module.js","sourceRoot":"","sources":["lac.module.ts"],"names":[],"mappings":";;;AAAA,sCAAyC;AACzC,6CAA8C;AAQ9C;IAAA;IAEA,CAAC;IAFY,SAAS;QANrB,eAAQ,CAAC;YACN,YAAY,EAAE,CAAC,2BAAa,CAAC;YAC7B,eAAe,EAAE,CAAC,2BAAa,CAAC;YAChC,OAAO,EAAE,CAAC,2BAAa,CAAC;SAC3B,CAAC;OAEW,SAAS,CAErB;IAAD,gBAAC;CAAA,AAFD,IAEC;AAFY,8BAAS","sourcesContent":["import { NgModule } from \"@angular/core\";\nimport { LACAComponent } from \"./a.component\";\n\n@NgModule({\n    declarations: [LACAComponent],\n    entryComponents: [LACAComponent],\n    exports: [LACAComponent]\n})\n\nexport class LACModule {\n\n}"]}`

`WARNING in ./src/app/dynload/ng-module-loader/nml-lazy.module.js.map 1:10`
`Module parse failed: Unexpected token (1:10)`
`You may need an appropriate loader to handle this file type.`
`> {"version":3,"file":"nml-lazy.module.js","sourceRoot":"","sources":["nml-lazy.module.ts"],"names":[],"mappings":";;;AAAA,sCAAuC;AACvC,6CAA4C;AAO5C;IAAA;IAEA,CAAC;IAFY,aAAa;QALzB,eAAQ,CAAC;YACN,YAAY,EAAE,CAAC,2BAAa,CAAC;YAC7B,eAAe,EAAE,CAAC,2BAAa,CAAC;SACnC,CAAC;OAEW,aAAa,CAEzB;IAAD,oBAAC;CAAA,AAFD,IAEC;AAFY,sCAAa","sourcesContent":["import {NgModule} from \"@angular/core\";\nimport {NMLBComponent} from \"./b.component\";\n\n@NgModule({\n    declarations: [NMLBComponent],\n    entryComponents: [NMLBComponent]\n})\n\nexport class NMLLazyModule {\n\n}"]}`

`WARNING in ./src/app/dynload/ng-module-loader/nml.module.js.map 1:10`
`Module parse failed: Unexpected token (1:10)`
`You may need an appropriate loader to handle this file type.`
`> {"version":3,"file":"nml.module.js","sourceRoot":"","sources":["nml.module.ts"],"names":[],"mappings":";;;AAAA,sCAAsF;AACtF,6CAA4C;AAQ5C;IAAA;IAEA,CAAC;IAFY,SAAS;QANrB,eAAQ,CAAC;YACN,YAAY,EAAE,CAAC,2BAAa,CAAC;YAC7B,eAAe,EAAE,CAAC,2BAAa,CAAC;YAChC,OAAO,EAAE,CAAC,2BAAa,CAAC;SAC3B,CAAC;OAEW,SAAS,CAErB;IAAD,gBAAC;CAAA,AAFD,IAEC;AAFY,8BAAS","sourcesContent":["import {NgModule, NgModuleFactoryLoader, SystemJsNgModuleLoader} from \"@angular/core\";\nimport {NMLAComponent} from \"./a.component\";\n\n@NgModule({\n    declarations: [NMLAComponent],\n    entryComponents: [NMLAComponent],\n    exports: [NMLAComponent]\n})\n\nexport class NMLModule {\n\n}"]}`

`WARNING in ./src/app/dynload/on-the-fly/otf.module.js.map 1:10`
`Module parse failed: Unexpected token (1:10)`
`You may need an appropriate loader to handle this file type.`
`> {"version":3,"file":"otf.module.js","sourceRoot":"","sources":["otf.module.ts"],"names":[],"mappings":";;;AAAA,sCAAuC;AACvC,6CAA4C;AAQ5C;IAAA;IAEA,CAAC;IAFY,SAAS;QANrB,eAAQ,CAAC;YACN,YAAY,EAAE,CAAC,2BAAa,CAAC;YAC7B,eAAe,EAAE,CAAC,2BAAa,CAAC;YAChC,OAAO,EAAE,CAAC,2BAAa,CAAC;SAC3B,CAAC;OAEW,SAAS,CAErB;IAAD,gBAAC;CAAA,AAFD,IAEC;AAFY,8BAAS","sourcesContent":["import {NgModule} from \"@angular/core\";\nimport {OTFAComponent} from \"./a.component\";\n\n@NgModule({\n    declarations: [OTFAComponent],\n    entryComponents: [OTFAComponent],\n    exports: [OTFAComponent]\n})\n\nexport class OTFModule {\n\n}"]}`
`ℹ ｢wdm｣: Compiled with warnings.`
`^C`
`Georges-MacBook-Pro:dyncompload goremo$ npm start`

`> dyncompload@0.0.0 start /Users/goremo/Documents/angular/dynamic component loading/dyncompload`
`> ng serve`

`** Angular Live Development Server is listening on localhost:4200, open your browser on http://localhost:4200/ **`
                                                                                                 
`Date: 2019-05-13T06:25:10.086Z`
`Hash: 38796ab4a74b62a85e8a`
`Time: 7970ms`
`chunk {es2015-polyfills} es2015-polyfills.js, es2015-polyfills.js.map (es2015-polyfills) 284 kB [initial] [rendered]`
`chunk {main} main.js, main.js.map (main) 83.2 kB [initial] [rendered]`
`chunk {polyfills} polyfills.js, polyfills.js.map (polyfills) 236 kB [initial] [rendered]`
`chunk {runtime} runtime.js, runtime.js.map (runtime) 6.08 kB [entry] [rendered]`
`chunk {styles} styles.js, styles.js.map (styles) 16.3 kB [initial] [rendered]`
`chunk {vendor} vendor.js, vendor.js.map (vendor) 3.77 MB [initial] [rendered]`

`WARNING in ./src/app/app.component.spec.ts`
`Module build failed (from ./node_modules/@ngtools/webpack/src/index.js):`
`Error: /Users/goremo/Documents/angular/dynamic component loading/dyncompload/src/app/app.component.spec.ts is missing from the TypeScript compilation. Please make sure it is in your tsconfig via the 'files' or 'include' property.`
    `at AngularCompilerPlugin.getCompiledFile (/Users/goremo/Documents/angular/dynamic component loading/dyncompload/node_modules/@ngtools/webpack/src/angular_compiler_plugin.js:752:23)`
    `at plugin.done.then (/Users/goremo/Documents/angular/dynamic component loading/dyncompload/node_modules/@ngtools/webpack/src/loader.js:41:31)`
    `at <anonymous>`
    `at process._tickCallback (internal/process/next_tick.js:188:7)`

`WARNING in ./src/app/dashboard/dashboard.component.spec.ts`
`Module build failed (from ./node_modules/@ngtools/webpack/src/index.js):`
`Error: /Users/goremo/Documents/angular/dynamic component loading/dyncompload/src/app/dashboard/dashboard.component.spec.ts is missing from the TypeScript compilation. Please make sure it is in your tsconfig via the 'files' or 'include' property.`
    `at AngularCompilerPlugin.getCompiledFile (/Users/goremo/Documents/angular/dynamic component loading/dyncompload/node_modules/@ngtools/webpack/src/angular_compiler_plugin.js:752:23)`
    `at plugin.done.then (/Users/goremo/Documents/angular/dynamic component loading/dyncompload/node_modules/@ngtools/webpack/src/loader.js:41:31)`
    `at <anonymous>`
    `at process._tickCallback (internal/process/next_tick.js:188:7)`

`WARNING in ./src/app/dynload/loaded-and-compiled/a.component.js.map 1:10`
`Module parse failed: Unexpected token (1:10)`
`You may need an appropri`ate loader to handle this file type.
> {"version":3,"file":"a.component.js","sourceRoot":"","sources":["a.component.ts"],"names":[],"mappings":";;;AAIA,sCAA2F;AAU3F;IAII,uBAAoB,SAAmB,EAAU,SAAmB;QAAhD,cAAS,GAAT,SAAS,CAAU;QAAU,cAAS,GAAT,SAAS,CAAU;QAChE,IAAI,CAAC,UAAU,GAAG,8BAA8B,CAAC;IACrD,CAAC;IAED,4DAA4D;IAC5D,uCAAe,GAAf;QAAA,iBAQC;QAPG,oDAAO,aAAW,KAAI,CAAC,UAAY,MAAE,IAAI,CAAC,UAAC,MAAM;YAC7C,KAAI,CAAC,SAAS,CAAC,kCAAkC,CAAC,MAAM,CAAC,aAAa,CAAC;iBAClE,IAAI,CAAC,UAAC,QAAQ;gBACX,IAAM,OAAO,GAAG,QAAQ,CAAC,kBAAkB,CAAC,CAAC,CAAC,CAAC;gBAC/C,KAAI,CAAC,UAAU,CAAC,eAAe,CAAC,OAAO,CAAC,CAAC;YAC7C,CAAC,CAAC,CAAA;QACV,CAAC,CAAC,CAAA;IACN,CAAC;IAhB4C;QAA5C,gBAAS,CAAC,IAAI,EAAE,EAAE,IAAI,EAAE,uBAAgB,EAAE,CAAC;0CAAa,uBAAgB;qDAAC;IADjE,aAAa;QANzB,gBAAS,CAAC;YAEP,QAAQ,EAAE,iBAAiB;YAC3B,QAAQ,EAAE,2EAA2E;SACxF,CAAC;iDAMiC,eAAQ,EAAqB,eAAQ;OAJ3D,aAAa,CAkBzB;IAAD,oBAAC;CAAA,AAlBD,IAkBC;AAlBY,sCAAa","sourcesContent":["declare var module: {\n    id: string;\n}\n\nimport { Compiler, Component, Injector, ViewChild, ViewContainerRef } from \"@angular/core\";\n\ndeclare const System;\n\n@Component({\n    moduleId: module.id,\n    selector: 'lac-a-component',\n    template: 'I am _A component that inserts dynamic B component below: <div #vc></div>'\n})\n\nexport class LACAComponent {\n    @ViewChild('vc', { read: ViewContainerRef }) _container: ViewContainerRef;\n    currentMod;\n\n    constructor(private _compiler: Compiler, private _injector: Injector) {\n        this.currentMod = 'dashboard/lac-lazy.module.js';\n    }\n\n    // 'src/app/dynload/loaded-and-compiled/lac-lazyC.module.js'\n    ngAfterViewInit() {\n        import(`src/app/${this.currentMod}`).then((module) => {\n            this._compiler.compileModuleAndAllComponentsAsync(module.LACLazyModule)\n                .then((compiled) => {\n                    const factory = compiled.componentFactories[0];\n                    this._container.createComponent(factory);\n                })\n        })\n    }\n}\n"]}

WARNING in ./src/app/dynload/factory-resolver/a.component.js.map 1:10
Module parse failed: Unexpected token (1:10)
You may need an appropriate loader to handle this file type.
> {"version":3,"file":"a.component.js","sourceRoot":"","sources":["a.component.ts"],"names":[],"mappings":";;;AAIA,sCAAiG;AACjG,6CAA6C;AAQ7C;IAGI,sBAAoB,SAAmC;QAAnC,cAAS,GAAT,SAAS,CAA0B;IAEvD,CAAC;IAED,sCAAe,GAAf;QACI,IAAM,UAAU,GAAG,IAAI,CAAC,SAAS,CAAC,uBAAuB,CAAC,0BAAY,CAAC,CAAC;QACxE,IAAI,CAAC,UAAU,CAAC,eAAe,CAAC,UAAU,CAAC,CAAC;IAChD,CAAC;IAT4C;QAA5C,gBAAS,CAAC,IAAI,EAAE,EAAE,IAAI,EAAE,uBAAgB,EAAE,CAAC;0CAAa,uBAAgB;oDAAC;IADjE,YAAY;QANxB,gBAAS,CAAC;YAEP,QAAQ,EAAE,gBAAgB;YAC1B,QAAQ,EAAE,0EAA0E;SACvF,CAAC;iDAKiC,+BAAwB;OAH9C,YAAY,CAWxB;IAAD,mBAAC;CAAA,AAXD,IAWC;AAXY,oCAAY","sourcesContent":["declare var module: {\n    id: string;\n}\n\nimport { Component, ComponentFactoryResolver, ViewChild, ViewContainerRef } from \"@angular/core\";\nimport { FRBComponent } from \"./b.component\";\n\n@Component({\n    moduleId: module.id,\n    selector: 'fr-a-component',\n    template: 'I am A component that inserts dynamic B component below: <div #vc></div>'\n})\n\nexport class FRAComponent {\n    @ViewChild('vc', { read: ViewContainerRef }) _container: ViewContainerRef;\n\n    constructor(private _resolver: ComponentFactoryResolver) {\n\n    }\n\n    ngAfterViewInit() {\n        const cmpFactory = this._resolver.resolveComponentFactory(FRBComponent);\n        this._container.createComponent(cmpFactory);\n    }\n}"]}

WARNING in ./src/app/dynload/on-the-fly/a.component.js.map 1:10
Module parse failed: Unexpected token (1:10)
You may need an appropriate loader to handle this file type.
> {"version":3,"file":"a.component.js","sourceRoot":"","sources":["a.component.ts"],"names":[],"mappings":";;;AAIA,sCAAkH;AAQlH;IAGI,uBAAoB,SAAmB,EAC3B,SAAmB,EACnB,EAAoB;QAFZ,cAAS,GAAT,SAAS,CAAU;QAC3B,cAAS,GAAT,SAAS,CAAU;QACnB,OAAE,GAAF,EAAE,CAAkB;IAChC,CAAC;IAED,uCAAe,GAAf;QAAA,iBAeC;QAdG,IAAM,QAAQ,GAAG,4BAA4B,CAAC;QAE9C,IAAM,MAAM,GAAG,gBAAS,CAAC,EAAE,QAAQ,EAAE,QAAQ,EAAE,CAAC;YAAC;YACjD,CAAC;YAAD,cAAC;QAAD,CAAC,AADgD,IAC/C,CAAC;QACH,IAAM,SAAS,GAAG,eAAQ,CAAC,EAAE,YAAY,EAAE,CAAC,MAAM,CAAC,EAAE,CAAC;YAAC;YACvD,CAAC;YAAD,cAAC;QAAD,CAAC,AADsD,IACrD,CAAC;QAEH,IAAI,CAAC,SAAS,CAAC,kCAAkC,CAAC,SAAS,CAAC;aACvD,IAAI,CAAC,UAAC,SAAS;YACZ,IAAM,CAAC,GAAG,SAAS,CAAC,kBAAkB,CAAC,CAAC,CAAC,CAAC;YAC1C,IAAM,MAAM,GAAG,CAAC,CAAC,MAAM,CAAC,KAAI,CAAC,SAAS,EAAE,EAAE,EAAE,IAAI,EAAE,KAAI,CAAC,EAAE,CAAC,CAAC;YAC3D,MAAM,CAAC,QAAQ,CAAC,IAAI,GAAG,aAAa,CAAC;YACrC,KAAI,CAAC,UAAU,CAAC,MAAM,CAAC,MAAM,CAAC,QAAQ,CAAC,CAAC;QAC5C,CAAC,CAAC,CAAA;IACV,CAAC;IAtB4C;QAA5C,gBAAS,CAAC,IAAI,EAAE,EAAE,IAAI,EAAE,uBAAgB,EAAE,CAAC;0CAAa,uBAAgB;qDAAC;IADjE,aAAa;QANzB,gBAAS,CAAC;YAEP,QAAQ,EAAE,iBAAiB;YAC3B,QAAQ,EAAE,0EAA0E;SACvF,CAAC;iDAKiC,eAAQ;YAChB,eAAQ;YACf,kBAAW;OALlB,aAAa,CAwBzB;IAAD,oBAAC;CAAA,AAxBD,IAwBC;AAxBY,sCAAa","sourcesContent":["declare var module: {\n    id: string;\n}\n\nimport { Compiler, Component, Injector, NgModule, NgModuleRef, ViewChild, ViewContainerRef } from \"@angular/core\";\n\n@Component({\n    moduleId: module.id,\n    selector: 'otf-a-component',\n    template: 'I am A component that inserts dynamic B component below: <div #vc></div>'\n})\n\nexport class OTFAComponent {\n    @ViewChild('vc', { read: ViewContainerRef }) _container: ViewContainerRef;\n\n    constructor(private _compiler: Compiler,\n        private _injector: Injector,\n        private _m: NgModuleRef<any>) {\n    }\n\n    ngAfterViewInit() {\n        const template = '<span>I am {{name}}</span>';\n\n        const tmpCmp = Component({ template: template })(class {\n        });\n        const tmpModule = NgModule({ declarations: [tmpCmp] })(class {\n        });\n\n        this._compiler.compileModuleAndAllComponentsAsync(tmpModule)\n            .then((factories) => {\n                const f = factories.componentFactories[0];\n                const cmpRef = f.create(this._injector, [], null, this._m);\n                cmpRef.instance.name = 'B component';\n                this._container.insert(cmpRef.hostView);\n            })\n    }\n}"]}

WARNING in ./src/app/dynload/ng-module-loader/a.component.js.map 1:10
Module parse failed: Unexpected token (1:10)
You may need an appropriate loader to handle this file type.
> {"version":3,"file":"a.component.js","sourceRoot":"","sources":["a.component.ts"],"names":[],"mappings":";;;AAIA,sCAGuB;AACvB,6CAA4C;AAc5C;IAGI,uBAAoB,SAAmB,EAAU,MAA6B;QAA1D,cAAS,GAAT,SAAS,CAAU;QAAU,WAAM,GAAN,MAAM,CAAuB;IAE9E,CAAC;IAED,uCAAe,GAAf;QAAA,iBAOC;QANG,IAAI,CAAC,MAAM,CAAC,IAAI,CAAC,uDAAuD,CAAC,CAAC,IAAI,CAAC,UAAC,OAAO;YACnF,IAAM,MAAM,GAAG,OAAO,CAAC,MAAM,CAAC,KAAI,CAAC,SAAS,CAAC,CAAC;YAC9C,IAAM,QAAQ,GAAG,MAAM,CAAC,wBAAwB,CAAC;YACjD,IAAM,UAAU,GAAG,QAAQ,CAAC,uBAAuB,CAAC,2BAAa,CAAC,CAAC;YACnE,KAAI,CAAC,UAAU,CAAC,eAAe,CAAC,UAAU,CAAC,CAAC;QAChD,CAAC,CAAC,CAAC;IACP,CAAC;IAb0C;QAA1C,gBAAS,CAAC,IAAI,EAAE,EAAC,IAAI,EAAE,uBAAgB,EAAC,CAAC;0CAAa,uBAAgB;qDAAC;IAD/D,aAAa;QAZzB,gBAAS,CAAC;YAEP,QAAQ,EAAE,iBAAiB;YAC3B,SAAS,EAAE;gBACP;oBACI,OAAO,EAAE,4BAAqB;oBAC9B,QAAQ,EAAE,6BAAsB;iBACnC;aACJ;YACD,QAAQ,EAAE,0EAA0E;SACvF,CAAC;iDAKiC,eAAQ,EAAkB,4BAAqB;OAHrE,aAAa,CAezB;IAAD,oBAAC;CAAA,AAfD,IAeC;AAfY,sCAAa","sourcesContent":["declare var module: {\n    id: string;\n}\n\nimport {\n    Component, Injector, NgModuleFactoryLoader, SystemJsNgModuleLoader, ViewChild,\n    ViewContainerRef\n} from \"@angular/core\";\nimport {NMLBComponent} from \"./b.component\";\n\n@Component({\n    moduleId: module.id,\n    selector: 'nml-a-component',\n    providers: [\n        {\n            provide: NgModuleFactoryLoader,\n            useClass: SystemJsNgModuleLoader\n        }\n    ],\n    template: 'I am A component that inserts dynamic B component below: <div #vc></div>'\n})\n\nexport class NMLAComponent {\n    @ViewChild('vc', {read: ViewContainerRef}) _container: ViewContainerRef;\n\n    constructor(private _injector: Injector, private loader: NgModuleFactoryLoader) {\n\n    }\n\n    ngAfterViewInit() {\n        this.loader.load('app/ng-module-loader/nml-lazy.module.js#NMLLazyModule').then((factory) => {\n            const module = factory.create(this._injector);\n            const resolver = module.componentFactoryResolver;\n            const cmpFactory = resolver.resolveComponentFactory(NMLBComponent);\n            this._container.createComponent(cmpFactory);\n        });\n    }\n}"]}

WARNING in ./src/app/dynload/factory-resolver/b.component.js.map 1:10
Module parse failed: Unexpected token (1:10)
You may need an appropriate loader to handle this file type.
> {"version":3,"file":"b.component.js","sourceRoot":"","sources":["b.component.ts"],"names":[],"mappings":";;;AAIA,sCAAwC;AAQxC;IACI;IAEA,CAAC;IAHQ,YAAY;QANxB,gBAAS,CAAC;YAEP,QAAQ,EAAE,gBAAgB;YAC1B,QAAQ,EAAE,+BAA+B;SAC5C,CAAC;;OAEW,YAAY,CAIxB;IAAD,mBAAC;CAAA,AAJD,IAIC;AAJY,oCAAY","sourcesContent":["declare var module: {\n    id: string;\n}\n\nimport {Component} from \"@angular/core\";\n\n@Component({\n    moduleId: module.id,\n    selector: 'fr-b-component',\n    template: '<span>I am B component</span>'\n})\n\nexport class FRBComponent {\n    constructor() {\n\n    }\n}"]}

WARNING in ./src/app/dynload/loaded-and-compiled/b.component.js.map 1:10
Module parse failed: Unexpected token (1:10)
You may need an appropriate loader to handle this file type.
> {"version":3,"file":"b.component.js","sourceRoot":"","sources":["b.component.ts"],"names":[],"mappings":";;;AAIA,sCAAwC;AAQxC;IACI;IAEA,CAAC;IAHQ,aAAa;QANzB,gBAAS,CAAC;YAEP,QAAQ,EAAE,iBAAiB;YAC3B,QAAQ,EAAE,+BAA+B;SAC5C,CAAC;;OAEW,aAAa,CAIzB;IAAD,oBAAC;CAAA,AAJD,IAIC;AAJY,sCAAa","sourcesContent":["declare var module: {\n    id: string;\n}\n\nimport {Component} from \"@angular/core\";\n\n@Component({\n    moduleId: module.id,\n    selector: 'lac-b-component',\n    template: '<span>I am B component</span>'\n})\n\nexport class LACBComponent {\n    constructor() {\n\n    }\n}"]}

WARNING in ./src/app/dynload/ng-module-loader/b.component.js.map 1:10
Module parse failed: Unexpected token (1:10)
You may need an appropriate loader to handle this file type.
> {"version":3,"file":"b.component.js","sourceRoot":"","sources":["b.component.ts"],"names":[],"mappings":";;;AAIA,sCAAwC;AAQxC;IACI;IAEA,CAAC;IAHQ,aAAa;QANzB,gBAAS,CAAC;YAEP,QAAQ,EAAE,iBAAiB;YAC3B,QAAQ,EAAE,+BAA+B;SAC5C,CAAC;;OAEW,aAAa,CAIzB;IAAD,oBAAC;CAAA,AAJD,IAIC;AAJY,sCAAa","sourcesContent":["declare var module: {\n    id: string;\n}\n\nimport {Component} from \"@angular/core\";\n\n@Component({\n    moduleId: module.id,\n    selector: 'nml-b-component',\n    template: '<span>I am B component</span>'\n})\n\nexport class NMLBComponent {\n    constructor() {\n\n    }\n}"]}

WARNING in ./src/app/dynload/factory-resolver/fr.module.js.map 1:10
Module parse failed: Unexpected token (1:10)
You may need an appropriate loader to handle this file type.
> {"version":3,"file":"fr.module.js","sourceRoot":"","sources":["fr.module.ts"],"names":[],"mappings":";;;AAAA,sCAAuC;AACvC,6CAA2C;AAC3C,6CAA2C;AAQ3C;IAAA;IAEA,CAAC;IAFY,QAAQ;QANpB,eAAQ,CAAC;YACN,YAAY,EAAE,CAAC,0BAAY,EAAE,0BAAY,CAAC;YAC1C,eAAe,EAAE,CAAC,0BAAY,EAAE,0BAAY,CAAC;YAC7C,OAAO,EAAE,CAAC,0BAAY,EAAE,0BAAY,CAAC;SACxC,CAAC;OAEW,QAAQ,CAEpB;IAAD,eAAC;CAAA,AAFD,IAEC;AAFY,4BAAQ","sourcesContent":["import {NgModule} from \"@angular/core\";\nimport {FRAComponent} from \"./a.component\";\nimport {FRBComponent} from \"./b.component\";\n\n@NgModule({\n    declarations: [FRAComponent, FRBComponent],\n    entryComponents: [FRAComponent, FRBComponent],\n    exports: [FRAComponent, FRBComponent]\n})\n\nexport class FRModule {\n\n}"]}

WARNING in ./src/app/dynload/loaded-and-compiled/lac-lazy.module.js.map 1:10
Module parse failed: Unexpected token (1:10)
You may need an appropriate loader to handle this file type.
> {"version":3,"file":"lac-lazy.module.js","sourceRoot":"","sources":["lac-lazy.module.ts"],"names":[],"mappings":";;;AAAA,sCAAuC;AACvC,6CAA4C;AAM5C;IAAA;IAEA,CAAC;IAFY,aAAa;QAJzB,eAAQ,CAAC;YACN,YAAY,EAAE,CAAC,2BAAa,CAAC;SAChC,CAAC;OAEW,aAAa,CAEzB;IAAD,oBAAC;CAAA,AAFD,IAEC;AAFY,sCAAa","sourcesContent":["import {NgModule} from '@angular/core';\nimport {LACBComponent} from './b.component';\n\n@NgModule({\n    declarations: [LACBComponent]\n})\n\nexport class LACLazyModule {\n\n}"]}

WARNING in ./src/app/dashboard/lac-lazy.module.js.map 1:10
Module parse failed: Unexpected token (1:10)
You may need an appropriate loader to handle this file type.
> {"version":3,"file":"lac-lazy.module.js","sourceRoot":"","sources":["lac-lazy.module.ts"],"names":[],"mappings":";;;AAAA,sCAAuC;AACvC,6DAAyD;AAMzD;IAAA;IAEA,CAAC;IAFY,aAAa;QAJzB,eAAQ,CAAC;YACN,YAAY,EAAE,CAAC,wCAAkB,CAAC;SACrC,CAAC;OAEW,aAAa,CAEzB;IAAD,oBAAC;CAAA,AAFD,IAEC;AAFY,sCAAa","sourcesContent":["import {NgModule} from '@angular/core';\nimport {DashboardComponent} from './dashboard.component';\n\n@NgModule({\n    declarations: [DashboardComponent]\n})\n\nexport class LACLazyModule {\n\n}"]}

WARNING in ./src/app/dynload/loaded-and-compiled/lac.module.js.map 1:10
Module parse failed: Unexpected token (1:10)
You may need an appropriate loader to handle this file type.
> {"version":3,"file":"lac.module.js","sourceRoot":"","sources":["lac.module.ts"],"names":[],"mappings":";;;AAAA,sCAAyC;AACzC,6CAA8C;AAQ9C;IAAA;IAEA,CAAC;IAFY,SAAS;QANrB,eAAQ,CAAC;YACN,YAAY,EAAE,CAAC,2BAAa,CAAC;YAC7B,eAAe,EAAE,CAAC,2BAAa,CAAC;YAChC,OAAO,EAAE,CAAC,2BAAa,CAAC;SAC3B,CAAC;OAEW,SAAS,CAErB;IAAD,gBAAC;CAAA,AAFD,IAEC;AAFY,8BAAS","sourcesContent":["import { NgModule } from \"@angular/core\";\nimport { LACAComponent } from \"./a.component\";\n\n@NgModule({\n    declarations: [LACAComponent],\n    entryComponents: [LACAComponent],\n    exports: [LACAComponent]\n})\n\nexport class LACModule {\n\n}"]}

WARNING in ./src/app/dynload/ng-module-loader/nml-lazy.module.js.map 1:10
Module parse failed: Unexpected token (1:10)
You may need an appropriate loader to handle this file type.
> {"version":3,"file":"nml-lazy.module.js","sourceRoot":"","sources":["nml-lazy.module.ts"],"names":[],"mappings":";;;AAAA,sCAAuC;AACvC,6CAA4C;AAO5C;IAAA;IAEA,CAAC;IAFY,aAAa;QALzB,eAAQ,CAAC;YACN,YAAY,EAAE,CAAC,2BAAa,CAAC;YAC7B,eAAe,EAAE,CAAC,2BAAa,CAAC;SACnC,CAAC;OAEW,aAAa,CAEzB;IAAD,oBAAC;CAAA,AAFD,IAEC;AAFY,sCAAa","sourcesContent":["import {NgModule} from \"@angular/core\";\nimport {NMLBComponent} from \"./b.component\";\n\n@NgModule({\n    declarations: [NMLBComponent],\n    entryComponents: [NMLBComponent]\n})\n\nexport class NMLLazyModule {\n\n}"]}

WARNING in ./src/app/dynload/ng-module-loader/nml.module.js.map 1:10
Module parse failed: Unexpected token (1:10)
You may need an appropriate loader to handle this file type.
> {"version":3,"file":"nml.module.js","sourceRoot":"","sources":["nml.module.ts"],"names":[],"mappings":";;;AAAA,sCAAsF;AACtF,6CAA4C;AAQ5C;IAAA;IAEA,CAAC;IAFY,SAAS;QANrB,eAAQ,CAAC;YACN,YAAY,EAAE,CAAC,2BAAa,CAAC;YAC7B,eAAe,EAAE,CAAC,2BAAa,CAAC;YAChC,OAAO,EAAE,CAAC,2BAAa,CAAC;SAC3B,CAAC;OAEW,SAAS,CAErB;IAAD,gBAAC;CAAA,AAFD,IAEC;AAFY,8BAAS","sourcesContent":["import {NgModule, NgModuleFactoryLoader, SystemJsNgModuleLoader} from \"@angular/core\";\nimport {NMLAComponent} from \"./a.component\";\n\n@NgModule({\n    declarations: [NMLAComponent],\n    entryComponents: [NMLAComponent],\n    exports: [NMLAComponent]\n})\n\nexport class NMLModule {\n\n}"]}

WARNING in ./src/app/dynload/on-the-fly/otf.module.js.map 1:10
Module parse failed: Unexpected token (1:10)
You may need an appropriate loader to handle this file type.
> {"version":3,"file":"otf.module.js","sourceRoot":"","sources":["otf.module.ts"],"names":[],"mappings":";;;AAAA,sCAAuC;AACvC,6CAA4C;AAQ5C;IAAA;IAEA,CAAC;IAFY,SAAS;QANrB,eAAQ,CAAC;YACN,YAAY,EAAE,CAAC,2BAAa,CAAC;YAC7B,eAAe,EAAE,CAAC,2BAAa,CAAC;YAChC,OAAO,EAAE,CAAC,2BAAa,CAAC;SAC3B,CAAC;OAEW,SAAS,CAErB;IAAD,gBAAC;CAAA,AAFD,IAEC;AAFY,8BAAS","sourcesContent":["import {NgModule} from \"@angular/core\";\nimport {OTFAComponent} from \"./a.component\";\n\n@NgModule({\n    declarations: [OTFAComponent],\n    entryComponents: [OTFAComponent],\n    exports: [OTFAComponent]\n})\n\nexport class OTFModule {\n\n}"]}
ℹ ｢wdm｣: Compiled with warnings.
ℹ ｢wdm｣: Compiling...
                                                                                                 
Date: 2019-05-13T06:42:15.040Z - Hash: 2022c53c0ccd8f5b9338 - Time: 1672ms
5 unchanged chunks
chunk {main} main.js, main.js.map (main) 81.7 kB [initial] [rendered]

WARNING in ./src/app/dynload/loaded-and-compiled/a.component.js.map 1:10
Module parse failed: Unexpected token (1:10)
You may need an appropriate loader to handle this file type.
> {"version":3,"file":"a.component.js","sourceRoot":"","sources":["a.component.ts"],"names":[],"mappings":";;;AAIA,sCAA2F;AAU3F;IAII,uBAAoB,SAAmB,EAAU,SAAmB;QAAhD,cAAS,GAAT,SAAS,CAAU;QAAU,cAAS,GAAT,SAAS,CAAU;QAChE,IAAI,CAAC,UAAU,GAAG,8BAA8B,CAAC;IACrD,CAAC;IAED,4DAA4D;IAC5D,uCAAe,GAAf;QAAA,iBAQC;QAPG,oDAAO,aAAW,KAAI,CAAC,UAAY,MAAE,IAAI,CAAC,UAAC,MAAM;YAC7C,KAAI,CAAC,SAAS,CAAC,kCAAkC,CAAC,MAAM,CAAC,aAAa,CAAC;iBAClE,IAAI,CAAC,UAAC,QAAQ;gBACX,IAAM,OAAO,GAAG,QAAQ,CAAC,kBAAkB,CAAC,CAAC,CAAC,CAAC;gBAC/C,KAAI,CAAC,UAAU,CAAC,eAAe,CAAC,OAAO,CAAC,CAAC;YAC7C,CAAC,CAAC,CAAA;QACV,CAAC,CAAC,CAAA;IACN,CAAC;IAhB4C;QAA5C,gBAAS,CAAC,IAAI,EAAE,EAAE,IAAI,EAAE,uBAAgB,EAAE,CAAC;0CAAa,uBAAgB;qDAAC;IADjE,aAAa;QANzB,gBAAS,CAAC;YAEP,QAAQ,EAAE,iBAAiB;YAC3B,QAAQ,EAAE,2EAA2E;SACxF,CAAC;iDAMiC,eAAQ,EAAqB,eAAQ;OAJ3D,aAAa,CAkBzB;IAAD,oBAAC;CAAA,AAlBD,IAkBC;AAlBY,sCAAa","sourcesContent":["declare var module: {\n    id: string;\n}\n\nimport { Compiler, Component, Injector, ViewChild, ViewContainerRef } from \"@angular/core\";\n\ndeclare const System;\n\n@Component({\n    moduleId: module.id,\n    selector: 'lac-a-component',\n    template: 'I am _A component that inserts dynamic B component below: <div #vc></div>'\n})\n\nexport class LACAComponent {\n    @ViewChild('vc', { read: ViewContainerRef }) _container: ViewContainerRef;\n    currentMod;\n\n    constructor(private _compiler: Compiler, private _injector: Injector) {\n        this.currentMod = 'dashboard/lac-lazy.module.js';\n    }\n\n    // 'src/app/dynload/loaded-and-compiled/lac-lazyC.module.js'\n    ngAfterViewInit() {\n        import(`src/app/${this.currentMod}`).then((module) => {\n            this._compiler.compileModuleAndAllComponentsAsync(module.LACLazyModule)\n                .then((compiled) => {\n                    const factory = compiled.componentFactories[0];\n                    this._container.createComponent(factory);\n                })\n        })\n    }\n}\n"]}

WARNING in ./src/app/dynload/factory-resolver/a.component.js.map 1:10
Module parse failed: Unexpected token (1:10)
You may need an appropriate loader to handle this file type.
> {"version":3,"file":"a.component.js","sourceRoot":"","sources":["a.component.ts"],"names":[],"mappings":";;;AAIA,sCAAiG;AACjG,6CAA6C;AAQ7C;IAGI,sBAAoB,SAAmC;QAAnC,cAAS,GAAT,SAAS,CAA0B;IAEvD,CAAC;IAED,sCAAe,GAAf;QACI,IAAM,UAAU,GAAG,IAAI,CAAC,SAAS,CAAC,uBAAuB,CAAC,0BAAY,CAAC,CAAC;QACxE,IAAI,CAAC,UAAU,CAAC,eAAe,CAAC,UAAU,CAAC,CAAC;IAChD,CAAC;IAT4C;QAA5C,gBAAS,CAAC,IAAI,EAAE,EAAE,IAAI,EAAE,uBAAgB,EAAE,CAAC;0CAAa,uBAAgB;oDAAC;IADjE,YAAY;QANxB,gBAAS,CAAC;YAEP,QAAQ,EAAE,gBAAgB;YAC1B,QAAQ,EAAE,0EAA0E;SACvF,CAAC;iDAKiC,+BAAwB;OAH9C,YAAY,CAWxB;IAAD,mBAAC;CAAA,AAXD,IAWC;AAXY,oCAAY","sourcesContent":["declare var module: {\n    id: string;\n}\n\nimport { Component, ComponentFactoryResolver, ViewChild, ViewContainerRef } from \"@angular/core\";\nimport { FRBComponent } from \"./b.component\";\n\n@Component({\n    moduleId: module.id,\n    selector: 'fr-a-component',\n    template: 'I am A component that inserts dynamic B component below: <div #vc></div>'\n})\n\nexport class FRAComponent {\n    @ViewChild('vc', { read: ViewContainerRef }) _container: ViewContainerRef;\n\n    constructor(private _resolver: ComponentFactoryResolver) {\n\n    }\n\n    ngAfterViewInit() {\n        const cmpFactory = this._resolver.resolveComponentFactory(FRBComponent);\n        this._container.createComponent(cmpFactory);\n    }\n}"]}

WARNING in ./src/app/dynload/on-the-fly/a.component.js.map 1:10
Module parse failed: Unexpected token (1:10)
You may need an appropriate loader to handle this file type.
> {"version":3,"file":"a.component.js","sourceRoot":"","sources":["a.component.ts"],"names":[],"mappings":";;;AAIA,sCAAkH;AAQlH;IAGI,uBAAoB,SAAmB,EAC3B,SAAmB,EACnB,EAAoB;QAFZ,cAAS,GAAT,SAAS,CAAU;QAC3B,cAAS,GAAT,SAAS,CAAU;QACnB,OAAE,GAAF,EAAE,CAAkB;IAChC,CAAC;IAED,uCAAe,GAAf;QAAA,iBAeC;QAdG,IAAM,QAAQ,GAAG,4BAA4B,CAAC;QAE9C,IAAM,MAAM,GAAG,gBAAS,CAAC,EAAE,QAAQ,EAAE,QAAQ,EAAE,CAAC;YAAC;YACjD,CAAC;YAAD,cAAC;QAAD,CAAC,AADgD,IAC/C,CAAC;QACH,IAAM,SAAS,GAAG,eAAQ,CAAC,EAAE,YAAY,EAAE,CAAC,MAAM,CAAC,EAAE,CAAC;YAAC;YACvD,CAAC;YAAD,cAAC;QAAD,CAAC,AADsD,IACrD,CAAC;QAEH,IAAI,CAAC,SAAS,CAAC,kCAAkC,CAAC,SAAS,CAAC;aACvD,IAAI,CAAC,UAAC,SAAS;YACZ,IAAM,CAAC,GAAG,SAAS,CAAC,kBAAkB,CAAC,CAAC,CAAC,CAAC;YAC1C,IAAM,MAAM,GAAG,CAAC,CAAC,MAAM,CAAC,KAAI,CAAC,SAAS,EAAE,EAAE,EAAE,IAAI,EAAE,KAAI,CAAC,EAAE,CAAC,CAAC;YAC3D,MAAM,CAAC,QAAQ,CAAC,IAAI,GAAG,aAAa,CAAC;YACrC,KAAI,CAAC,UAAU,CAAC,MAAM,CAAC,MAAM,CAAC,QAAQ,CAAC,CAAC;QAC5C,CAAC,CAAC,CAAA;IACV,CAAC;IAtB4C;QAA5C,gBAAS,CAAC,IAAI,EAAE,EAAE,IAAI,EAAE,uBAAgB,EAAE,CAAC;0CAAa,uBAAgB;qDAAC;IADjE,aAAa;QANzB,gBAAS,CAAC;YAEP,QAAQ,EAAE,iBAAiB;YAC3B,QAAQ,EAAE,0EAA0E;SACvF,CAAC;iDAKiC,eAAQ;YAChB,eAAQ;YACf,kBAAW;OALlB,aAAa,CAwBzB;IAAD,oBAAC;CAAA,AAxBD,IAwBC;AAxBY,sCAAa","sourcesContent":["declare var module: {\n    id: string;\n}\n\nimport { Compiler, Component, Injector, NgModule, NgModuleRef, ViewChild, ViewContainerRef } from \"@angular/core\";\n\n@Component({\n    moduleId: module.id,\n    selector: 'otf-a-component',\n    template: 'I am A component that inserts dynamic B component below: <div #vc></div>'\n})\n\nexport class OTFAComponent {\n    @ViewChild('vc', { read: ViewContainerRef }) _container: ViewContainerRef;\n\n    constructor(private _compiler: Compiler,\n        private _injector: Injector,\n        private _m: NgModuleRef<any>) {\n    }\n\n    ngAfterViewInit() {\n        const template = '<span>I am {{name}}</span>';\n\n        const tmpCmp = Component({ template: template })(class {\n        });\n        const tmpModule = NgModule({ declarations: [tmpCmp] })(class {\n        });\n\n        this._compiler.compileModuleAndAllComponentsAsync(tmpModule)\n            .then((factories) => {\n                const f = factories.componentFactories[0];\n                const cmpRef = f.create(this._injector, [], null, this._m);\n                cmpRef.instance.name = 'B component';\n                this._container.insert(cmpRef.hostView);\n            })\n    }\n}"]}

WARNING in ./src/app/dynload/ng-module-loader/a.component.js.map 1:10
Module parse failed: Unexpected token (1:10)
You may need an appropriate loader to handle this file type.
> {"version":3,"file":"a.component.js","sourceRoot":"","sources":["a.component.ts"],"names":[],"mappings":";;;AAIA,sCAGuB;AACvB,6CAA4C;AAc5C;IAGI,uBAAoB,SAAmB,EAAU,MAA6B;QAA1D,cAAS,GAAT,SAAS,CAAU;QAAU,WAAM,GAAN,MAAM,CAAuB;IAE9E,CAAC;IAED,uCAAe,GAAf;QAAA,iBAOC;QANG,IAAI,CAAC,MAAM,CAAC,IAAI,CAAC,uDAAuD,CAAC,CAAC,IAAI,CAAC,UAAC,OAAO;YACnF,IAAM,MAAM,GAAG,OAAO,CAAC,MAAM,CAAC,KAAI,CAAC,SAAS,CAAC,CAAC;YAC9C,IAAM,QAAQ,GAAG,MAAM,CAAC,wBAAwB,CAAC;YACjD,IAAM,UAAU,GAAG,QAAQ,CAAC,uBAAuB,CAAC,2BAAa,CAAC,CAAC;YACnE,KAAI,CAAC,UAAU,CAAC,eAAe,CAAC,UAAU,CAAC,CAAC;QAChD,CAAC,CAAC,CAAC;IACP,CAAC;IAb0C;QAA1C,gBAAS,CAAC,IAAI,EAAE,EAAC,IAAI,EAAE,uBAAgB,EAAC,CAAC;0CAAa,uBAAgB;qDAAC;IAD/D,aAAa;QAZzB,gBAAS,CAAC;YAEP,QAAQ,EAAE,iBAAiB;YAC3B,SAAS,EAAE;gBACP;oBACI,OAAO,EAAE,4BAAqB;oBAC9B,QAAQ,EAAE,6BAAsB;iBACnC;aACJ;YACD,QAAQ,EAAE,0EAA0E;SACvF,CAAC;iDAKiC,eAAQ,EAAkB,4BAAqB;OAHrE,aAAa,CAezB;IAAD,oBAAC;CAAA,AAfD,IAeC;AAfY,sCAAa","sourcesContent":["declare var module: {\n    id: string;\n}\n\nimport {\n    Component, Injector, NgModuleFactoryLoader, SystemJsNgModuleLoader, ViewChild,\n    ViewContainerRef\n} from \"@angular/core\";\nimport {NMLBComponent} from \"./b.component\";\n\n@Component({\n    moduleId: module.id,\n    selector: 'nml-a-component',\n    providers: [\n        {\n            provide: NgModuleFactoryLoader,\n            useClass: SystemJsNgModuleLoader\n        }\n    ],\n    template: 'I am A component that inserts dynamic B component below: <div #vc></div>'\n})\n\nexport class NMLAComponent {\n    @ViewChild('vc', {read: ViewContainerRef}) _container: ViewContainerRef;\n\n    constructor(private _injector: Injector, private loader: NgModuleFactoryLoader) {\n\n    }\n\n    ngAfterViewInit() {\n        this.loader.load('app/ng-module-loader/nml-lazy.module.js#NMLLazyModule').then((factory) => {\n            const module = factory.create(this._injector);\n            const resolver = module.componentFactoryResolver;\n            const cmpFactory = resolver.resolveComponentFactory(NMLBComponent);\n            this._container.createComponent(cmpFactory);\n        });\n    }\n}"]}

WARNING in ./src/app/dynload/factory-resolver/b.component.js.map 1:10
Module parse failed: Unexpected token (1:10)
You may need an appropriate loader to handle this file type.
> {"version":3,"file":"b.component.js","sourceRoot":"","sources":["b.component.ts"],"names":[],"mappings":";;;AAIA,sCAAwC;AAQxC;IACI;IAEA,CAAC;IAHQ,YAAY;QANxB,gBAAS,CAAC;YAEP,QAAQ,EAAE,gBAAgB;YAC1B,QAAQ,EAAE,+BAA+B;SAC5C,CAAC;;OAEW,YAAY,CAIxB;IAAD,mBAAC;CAAA,AAJD,IAIC;AAJY,oCAAY","sourcesContent":["declare var module: {\n    id: string;\n}\n\nimport {Component} from \"@angular/core\";\n\n@Component({\n    moduleId: module.id,\n    selector: 'fr-b-component',\n    template: '<span>I am B component</span>'\n})\n\nexport class FRBComponent {\n    constructor() {\n\n    }\n}"]}

WARNING in ./src/app/dynload/loaded-and-compiled/b.component.js.map 1:10
Module parse failed: Unexpected token (1:10)
You may need an appropriate loader to handle this file type.
> {"version":3,"file":"b.component.js","sourceRoot":"","sources":["b.component.ts"],"names":[],"mappings":";;;AAIA,sCAAwC;AAQxC;IACI;IAEA,CAAC;IAHQ,aAAa;QANzB,gBAAS,CAAC;YAEP,QAAQ,EAAE,iBAAiB;YAC3B,QAAQ,EAAE,+BAA+B;SAC5C,CAAC;;OAEW,aAAa,CAIzB;IAAD,oBAAC;CAAA,AAJD,IAIC;AAJY,sCAAa","sourcesContent":["declare var module: {\n    id: string;\n}\n\nimport {Component} from \"@angular/core\";\n\n@Component({\n    moduleId: module.id,\n    selector: 'lac-b-component',\n    template: '<span>I am B component</span>'\n})\n\nexport class LACBComponent {\n    constructor() {\n\n    }\n}"]}

WARNING in ./src/app/dynload/ng-module-loader/b.component.js.map 1:10
Module parse failed: Unexpected token (1:10)
You may need an appropriate loader to handle this file type.
> {"version":3,"file":"b.component.js","sourceRoot":"","sources":["b.component.ts"],"names":[],"mappings":";;;AAIA,sCAAwC;AAQxC;IACI;IAEA,CAAC;IAHQ,aAAa;QANzB,gBAAS,CAAC;YAEP,QAAQ,EAAE,iBAAiB;YAC3B,QAAQ,EAAE,+BAA+B;SAC5C,CAAC;;OAEW,aAAa,CAIzB;IAAD,oBAAC;CAAA,AAJD,IAIC;AAJY,sCAAa","sourcesContent":["declare var module: {\n    id: string;\n}\n\nimport {Component} from \"@angular/core\";\n\n@Component({\n    moduleId: module.id,\n    selector: 'nml-b-component',\n    template: '<span>I am B component</span>'\n})\n\nexport class NMLBComponent {\n    constructor() {\n\n    }\n}"]}

WARNING in ./src/app/dynload/factory-resolver/fr.module.js.map 1:10
Module parse failed: Unexpected token (1:10)
You may need an appropriate loader to handle this file type.
> {"version":3,"file":"fr.module.js","sourceRoot":"","sources":["fr.module.ts"],"names":[],"mappings":";;;AAAA,sCAAuC;AACvC,6CAA2C;AAC3C,6CAA2C;AAQ3C;IAAA;IAEA,CAAC;IAFY,QAAQ;QANpB,eAAQ,CAAC;YACN,YAAY,EAAE,CAAC,0BAAY,EAAE,0BAAY,CAAC;YAC1C,eAAe,EAAE,CAAC,0BAAY,EAAE,0BAAY,CAAC;YAC7C,OAAO,EAAE,CAAC,0BAAY,EAAE,0BAAY,CAAC;SACxC,CAAC;OAEW,QAAQ,CAEpB;IAAD,eAAC;CAAA,AAFD,IAEC;AAFY,4BAAQ","sourcesContent":["import {NgModule} from \"@angular/core\";\nimport {FRAComponent} from \"./a.component\";\nimport {FRBComponent} from \"./b.component\";\n\n@NgModule({\n    declarations: [FRAComponent, FRBComponent],\n    entryComponents: [FRAComponent, FRBComponent],\n    exports: [FRAComponent, FRBComponent]\n})\n\nexport class FRModule {\n\n}"]}

WARNING in ./src/app/dynload/loaded-and-compiled/lac-lazy.module.js.map 1:10
Module parse failed: Unexpected token (1:10)
You may need an appropriate loader to handle this file type.
> {"version":3,"file":"lac-lazy.module.js","sourceRoot":"","sources":["lac-lazy.module.ts"],"names":[],"mappings":";;;AAAA,sCAAuC;AACvC,6CAA4C;AAM5C;IAAA;IAEA,CAAC;IAFY,aAAa;QAJzB,eAAQ,CAAC;YACN,YAAY,EAAE,CAAC,2BAAa,CAAC;SAChC,CAAC;OAEW,aAAa,CAEzB;IAAD,oBAAC;CAAA,AAFD,IAEC;AAFY,sCAAa","sourcesContent":["import {NgModule} from '@angular/core';\nimport {LACBComponent} from './b.component';\n\n@NgModule({\n    declarations: [LACBComponent]\n})\n\nexport class LACLazyModule {\n\n}"]}

WARNING in ./src/app/dashboard/lac-lazy.module.js.map 1:10
Module parse failed: Unexpected token (1:10)
You may need an appropriate loader to handle this file type.
> {"version":3,"file":"lac-lazy.module.js","sourceRoot":"","sources":["lac-lazy.module.ts"],"names":[],"mappings":";;;AAAA,sCAAuC;AACvC,6DAAyD;AAMzD;IAAA;IAEA,CAAC;IAFY,aAAa;QAJzB,eAAQ,CAAC;YACN,YAAY,EAAE,CAAC,wCAAkB,CAAC;SACrC,CAAC;OAEW,aAAa,CAEzB;IAAD,oBAAC;CAAA,AAFD,IAEC;AAFY,sCAAa","sourcesContent":["import {NgModule} from '@angular/core';\nimport {DashboardComponent} from './dashboard.component';\n\n@NgModule({\n    declarations: [DashboardComponent]\n})\n\nexport class LACLazyModule {\n\n}"]}

WARNING in ./src/app/dynload/loaded-and-compiled/lac.module.js.map 1:10
Module parse failed: Unexpected token (1:10)
You may need an appropriate loader to handle this file type.
> {"version":3,"file":"lac.module.js","sourceRoot":"","sources":["lac.module.ts"],"names":[],"mappings":";;;AAAA,sCAAyC;AACzC,6CAA8C;AAQ9C;IAAA;IAEA,CAAC;IAFY,SAAS;QANrB,eAAQ,CAAC;YACN,YAAY,EAAE,CAAC,2BAAa,CAAC;YAC7B,eAAe,EAAE,CAAC,2BAAa,CAAC;YAChC,OAAO,EAAE,CAAC,2BAAa,CAAC;SAC3B,CAAC;OAEW,SAAS,CAErB;IAAD,gBAAC;CAAA,AAFD,IAEC;AAFY,8BAAS","sourcesContent":["import { NgModule } from \"@angular/core\";\nimport { LACAComponent } from \"./a.component\";\n\n@NgModule({\n    declarations: [LACAComponent],\n    entryComponents: [LACAComponent],\n    exports: [LACAComponent]\n})\n\nexport class LACModule {\n\n}"]}

WARNING in ./src/app/dynload/ng-module-loader/nml-lazy.module.js.map 1:10
Module parse failed: Unexpected token (1:10)
You may need an appropriate loader to handle this file type.
> {"version":3,"file":"nml-lazy.module.js","sourceRoot":"","sources":["nml-lazy.module.ts"],"names":[],"mappings":";;;AAAA,sCAAuC;AACvC,6CAA4C;AAO5C;IAAA;IAEA,CAAC;IAFY,aAAa;QALzB,eAAQ,CAAC;YACN,YAAY,EAAE,CAAC,2BAAa,CAAC;YAC7B,eAAe,EAAE,CAAC,2BAAa,CAAC;SACnC,CAAC;OAEW,aAAa,CAEzB;IAAD,oBAAC;CAAA,AAFD,IAEC;AAFY,sCAAa","sourcesContent":["import {NgModule} from \"@angular/core\";\nimport {NMLBComponent} from \"./b.component\";\n\n@NgModule({\n    declarations: [NMLBComponent],\n    entryComponents: [NMLBComponent]\n})\n\nexport class NMLLazyModule {\n\n}"]}

WARNING in ./src/app/dynload/ng-module-loader/nml.module.js.map 1:10
Module parse failed: Unexpected token (1:10)
You may need an appropriate loader to handle this file type.
> {"version":3,"file":"nml.module.js","sourceRoot":"","sources":["nml.module.ts"],"names":[],"mappings":";;;AAAA,sCAAsF;AACtF,6CAA4C;AAQ5C;IAAA;IAEA,CAAC;IAFY,SAAS;QANrB,eAAQ,CAAC;YACN,YAAY,EAAE,CAAC,2BAAa,CAAC;YAC7B,eAAe,EAAE,CAAC,2BAAa,CAAC;YAChC,OAAO,EAAE,CAAC,2BAAa,CAAC;SAC3B,CAAC;OAEW,SAAS,CAErB;IAAD,gBAAC;CAAA,AAFD,IAEC;AAFY,8BAAS","sourcesContent":["import {NgModule, NgModuleFactoryLoader, SystemJsNgModuleLoader} from \"@angular/core\";\nimport {NMLAComponent} from \"./a.component\";\n\n@NgModule({\n    declarations: [NMLAComponent],\n    entryComponents: [NMLAComponent],\n    exports: [NMLAComponent]\n})\n\nexport class NMLModule {\n\n}"]}

WARNING in ./src/app/dynload/on-the-fly/otf.module.js.map 1:10
Module parse failed: Unexpected token (1:10)
You may need an appropriate loader to handle this file type.
> {"version":3,"file":"otf.module.js","sourceRoot":"","sources":["otf.module.ts"],"names":[],"mappings":";;;AAAA,sCAAuC;AACvC,6CAA4C;AAQ5C;IAAA;IAEA,CAAC;IAFY,SAAS;QANrB,eAAQ,CAAC;YACN,YAAY,EAAE,CAAC,2BAAa,CAAC;YAC7B,eAAe,EAAE,CAAC,2BAAa,CAAC;YAChC,OAAO,EAAE,CAAC,2BAAa,CAAC;SAC3B,CAAC;OAEW,SAAS,CAErB;IAAD,gBAAC;CAAA,AAFD,IAEC;AAFY,8BAAS","sourcesContent":["import {NgModule} from \"@angular/core\";\nimport {OTFAComponent} from \"./a.component\";\n\n@NgModule({\n    declarations: [OTFAComponent],\n    entryComponents: [OTFAComponent],\n    exports: [OTFAComponent]\n})\n\nexport class OTFModule {\n\n}"]}
ℹ ｢wdm｣: Compiled with warnings.

