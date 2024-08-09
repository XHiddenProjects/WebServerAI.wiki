**Functions** can be used to execute and run _WebServerAI_ which is loaded for JavaScript

## Loading (Required)
To load the software use this function
```js
{WebServerAI_Obj}.load();
```

## Submitting Data(Required)
This will submit data to the AI

```js
/*
* Submits the user's data
* $input is user's information
*/
(...).submit(($input)=>{
  if($input){
    // Functions go here
  }
});
```

## Adding commands (Required)
This function will automatically check for valid commands to send out.

```js
(...).submit(($input)=>{
  if($input){
    (...).addCmd($input); // Add command here
  }
});
```

### Sending data (Required)
This is to send the information to the AI to process.

```js
(...).submit(($input)=>{
  if($input){
    (...)
    (...).send($input, true);
  }
});
```

## Getting results
The results that the AI outputs

```js
(...).submit(($input)=>{
  if($input){
    (...)
    (...).results(($o)=>{
      // Returns an array
      console.log($o);
    });
  }
});
```