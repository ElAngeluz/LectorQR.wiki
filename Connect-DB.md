<h1>Código PHP para conectar el app</h1>

<h2>Compras.php </h2>

```php
 <?php
	include_once './DbConnect.php';
	function createNew() {
		 $response = array();
		$goalNum = $_POST["goalNo"];
		$cardNum = $_POST["cardNo"];
		$posDiff = $_POST["posDiff"];
				$db = new DbConnect();
	   // mysql query
		$query = "INSERT INTO prediction(goalNum,cardNum,posDiff) VALUES('$goalNum','$cardNum','$posDiff')";
		$result = mysql_query($query) or die(mysql_error());
		if ($result) {
			$response["error"] = false;
			$response["message"] = "Prediction added successfully!";
		} else {
			$response["error"] = true;
			$response["message"] = "Failed to add prediction!";
		}
	   // echo json response
		echo json_encode($response);
	}
	createNew();
?>
```

<h2>dbconnect.php </h2>

```php
<?php
	class DbConnect {  
		private $conn;       
		
		function __construct() {        
			// connecting to database
			$this->connect();
		}     
		
		function __destruct() {        
			$this->close();
		}     
		
		function connect() {        
			include_once dirname(__FILE__) . './config.php';                  
			$this->conn = mysqli_connect(DB_HOST, DB_USERNAME, DB_PASSWORD,DB_NAME,PORT) or die(mysqli_error());         
				 
			// returing connection resource
			return $this->conn;
		}      
		
		 // Close function          
		function close() {
			// close db connection
			mysqli_close($this->conn);
		}
	}
?>
```

<h2>dbconfig.php </h2>

```php
<?php
    // Database configuration
    define('DB_USERNAME', 'username');
    define('DB_PASSWORD', 'passsword');
    define('DB_HOST', 'server');
    define('DB_NAME', 'proyecto_inventario');
    define('PORT',3306);
?>
```

