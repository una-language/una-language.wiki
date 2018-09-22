## TLDR
```
npm install -g sova
echo console.log \'Hello World\!\' > index.sv
sova index.sv
```

# Step by step guide

### Installation
You can install _Sova_ transpiler globally like this:
```
npm install -g sova
```
or you can install it locally into your npm project like this:
```
npm init helloworld
cd helloworld
npm install --save-dev sova
```

### Hello world!
Now create `index.sv` file with source code:
```
console.log 'Hello world!'
```

If you installed _Sova_ transpiler globally just run the script like this:
```
sova index.sv
```
But if you installed it locally into your npm project you need to add a start script to your `package.json`
```json
{
 "scripts":{
  "start": "sova index.sv"
 },
 "devDependencies":{
  "sova":"x.x.x"
 }
}
```
and then you can just run
```
npm start
```
### Result
In both cases you will see `Hello World!` in your console <br/>
But if you have some troubles try to look at [the example]()