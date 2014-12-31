
## uart.on()
####Description
set the callback function to the uart event,<br />
"data" event supported, means there is data input from uart.

####Syntax
uart.on(method, [number/end_char], [function], [run_input])

####Parameters
method = "data", there is data input from uart.<br />
number/end_char: if pass in a number n<255, the callback will called when n chars are received. <br />
if n=0, will receive every char in buffer.<br />
if pass in a one char string "c", the callback will called when "c" is encounterd, or max n=255 received.<br />
function: callback function, event "data" has a callback like this: function(data) end<br />
run_input: 0 or 1, 0: input from uart will not go into lua interpreter, can accept binary data.<br />
1: input from uart will go into lua interpreter, and run.

####Returns
nil

####Example

```lua
    -- when 4 chars is received.
    uart.on("data", 4, 
      function(data)
        print("receive from uart:", data)
        if data=="quit" then 
          uart.on("data") 
        end        
    end, 0)
    -- when '\r' is received.
    uart.on("data", "\r", 
      function(data)
        print("receive from uart:", data)
        if data=="quit\r" then 
          uart.on("data") 
        end        
    end, 0)
```

####See also
**-**   []()

