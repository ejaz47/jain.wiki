### Step 1
Download slim zip from [Here](https://github.com/slimphp/Slim) and extract it to htdoc folder

### Step 2
Create file api.php in newly created folder

### step 3
Put following content in api.php

```
<?php
 
require 'Slim/Slim.php';
 
use \Slim\Slim;
 
Slim::registerAutoloader();
 
$app = new Slim();


// Authentication
$authMiddelware = function ($request, $response, $next) {

	// here check if header has token using $request->getHeaders()
    // $authorized = true;

    // if ($authorized) {
    //     // authorized, call next middleware
    //     return $next($request, $response);
    // }

    // return $response->withStatus(403);
};



$app->post('/login_gmail', function () use ($request, $response) {

    $json = $request->getBody(); // get provided body
    $data = json_decode($json, true); // parse the JSON into an assoc. array
    // do other tasks

    // =============== Your Logic and create output =================
    // 
    // 
    // 
    // 
    // 

    $sample_output = [
    	"success": true,
    	"data":[
    		"name": "ejaz",
    		"age": '27'
    	]
    ];

    return $response->withStatus(200)
        ->withHeader('Content-Type', 'application/json')
        ->write(json_encode($sample_output));
});





$app->post('/settings', function () use ($request, $response) {

    $json = $request->getBody(); // get provided body
    $data = json_decode($json, true); // parse the JSON into an assoc. array
    // do other tasks

    // =============== Your Logic and create output =================
    // 
    // 
    // 
    // 
    // 

    $sample_output = [
    	"success": true,
    	"data":[
    		"name": "ejaz",
    		"age": '27'
    	]
    ];

    return $response->withStatus(200)
        ->withHeader('Content-Type', 'application/json')
        ->write(json_encode($sample_output));
});





$app->post('/categories', function () use ($request, $response) {

    $json = $request->getBody(); // get provided body
    $data = json_decode($json, true); // parse the JSON into an assoc. array
    // do other tasks

    // =============== Your Logic and create output =================
    // 
    // 
    // 
    // 
    // 

    $sample_output = [
    	"success": true,
    	"data":[
    		"name": "ejaz",
    		"age": '27'
    	]
    ];

    return $response->withStatus(200)
        ->withHeader('Content-Type', 'application/json')
        ->write(json_encode($sample_output));
        
})->add($authMiddelware);



$app->run();
 
?>
```

### step 4
 In your browser navigate to the URL http://www.example.com/api.php/login_gmail