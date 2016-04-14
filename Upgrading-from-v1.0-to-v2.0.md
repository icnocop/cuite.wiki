# Required steps to upgrade from v1.0 to v2.0  
1. Remove all references to the old CUITe assembly.  
2. Add a reference to the new CUITe NuGet package appropriate to your version of Visual Studio and UI technology.  
3. Remove all instances of "CUITe_" in the source code.  
4. Replace all instances of ".Get<" with ".Find<".  
5. Replace all search properties with their equivalent fluent syntax.  
  For example, replace the following:  

| Old | New | Alternate |
|---|---|---|
| "Name=MyControlName"     | By.Name("MyControlName")    | .AndName("MyControlName") |
| "ControlId=1234"         | By.Id("1234")               | .AndId("1234")  |
| "Automationid=MyAutomationId" | By.Automationid("MyAutomationId") | .AndAutomationid("MyAutomationId") |
| "ClassName=MyClassName"  | By.ClassName("MyClassName") | .AndClassName("MyClassName") | 
All other search properties can use the generic `By.SearchProperties("OtherSearchProperty=Value")` or `.AndSearchProperties("OtherSearchProperty=Value")`  

The new fluent syntax requires adding the using statement `using CUITe.SearchConfigurations;`.

6. Replace all controls referenced by their old type to the new type.  
  For example, replace the following:  

| Old | New |  
|---|---|  
| SlButton | SilverlightButton |  
