# Things to know

| Category | Q | A |
|--|--|--|
| Setup | Run Pre-requisite checks (Install / Update) is erroring out | [Check/set your PowerShell execution policy to bypass](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy) |
|  | Where do I set solution ordering/layering  | This is configured in: _&lt;YourADORepo&gt;.json_ |
|  | How do I set individual build to go to specific environments | This is configured in: _build.yaml_<br>This is configured by:  |
| Build | When should I build in Debug mode? |  |
| Build | When should I build in Release mode? |  |
| Build | When should I build in SolutionPackager mode? |  |
| Build | When should I build in GenerateXRMTypes mode? |  |
|  | How do I find the source environment for a solution? | This is configured in: ..._&lt;solutionName&gt;/scripts/config.json_ |