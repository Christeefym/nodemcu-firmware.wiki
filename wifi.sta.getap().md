
## wifi.sta.getap()
####Description
scan and get ap list as a lua table into callback function.

####Syntax
wifi.sta.getap(function(table))

####Parameters
function(table): a callback function to receive ap table when scan is done<br />
    this function receive a table, the key is the ssid, value is other info in format: authmode,rssi,bssid,channel


####Returns
nil

####Example

```lua
    -- print ap list
    function listap(t)
      for k,v in pairs(t) do
        print(k.." : "..v)
      end
    end
    wifi.sta.getap(listap)
```

####See also
**-**   [wifi.sta.getip()](#ws_getip)

