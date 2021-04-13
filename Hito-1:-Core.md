# Documentación del Diseño de Software.

## Diseño

## Pruebas Unitarias

### TestRunner

```
public class TestRunner
{
	public static void main(String[] args)
	{
		Result result = JUnitCore.runClasses(CoffeeShopTestSuite.class);
		for(Failure failure : result.getFailures())
		{
			System.out.println(failure.toString());
		}
		System.out.println(result.wasSuccessful());
	}
}
```

### CoffeShopTestSuite

### ProductImplTest

### MenuTest

### OrderImplTest

### OrderFactoryTest

### OrderServiceTest