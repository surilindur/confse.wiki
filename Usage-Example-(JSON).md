Below is a small script to illustrate the usage of the plugin. It is just for reference! Do not take it too seriously. I have not tested that specific script, but it should give a general idea of how to use the plugin.
```
scriptname PunchinelloJSONTest

string_var JsonFile
string_var JsonKey
array_var TempArr

begin _Function {}

    PrintToConsole "PU: json test starting..."

    let JsonFile := "Data\PunchinelloTester.json"
    let JsonKey := "TestSection"

    PrintToConsole "PU: string (valid) --> " + $( JsonGetString JsonFile JsonKey + ".StringHere" "default" )
    PrintToConsole "PU: string (invalid) --> " + $( JsonGetString JsonFile JsonKey + ".StringHereNot" "default" )

    PrintToConsole "PU: int (valid) --> %.0f" ( JsonGetInt JsonFile JsonKey + ".IntHere" -1234 )
    PrintToConsole "PU: int (invalid) --> %.0f" ( JsonGetInt JsonFile JsonKey + ".IntHereNot" -1234 )

    PrintToConsole "PU: float (valid) --> %.6f" ( JsonGetFloat JsonFile JsonKey + ".FloatHere" 9.87654 )
    PrintToConsole "PU: float (invalid) --> %.6f" ( JsonGetFloat JsonFile JsonKey + ".FloatHereNot" 9.87654 )

    PrintToConsole "PU: form (valid) --> %i" ( JsonGetForm JsonFile JsonKey + ".FormHere" PlayerRef )
    PrintToConsole "PU: form (invalid) --> %i" ( JsonGetForm JsonFile JsonKey + ".FormHereNot" PlayerRef )

    let JsonKey := "WriteTestSection"

    JsonSetString JsonFile JsonKey + ".StringOut" "this little piggie went out to JSON"
    JsonSetInt JsonFile JsonKey + ".IntOut" 1984
    JsonSetFloat JsonFile JsonKey + ".FloatOut" 3.14
    JsonSetForm JsonFile JsonKey + ".FormOut" PlayerRef

    let JsonKey := "KeyListTestSection"

    foreach TempArr <- ( JsonListKeys JsonFile JsonKey )
        PrintToConsole "PU: key --> " + $( JsonKey ) + "." + $( TempArr["value"] )
    loop

    PrintToConsole "PU: test finished!"

    sv_Destruct JsonFile JsonKey

end
```