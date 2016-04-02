Asyn-script is a programming language I invented to solve the difficulties of programming that arise in scenarios like the following one. 

Assume that we are programming in C++, and we need to process tasks that can be categorized into 2 types. The first type includes any task which can be implemented by a C++ function call that carries out the task and returns immediately to the caller. For example, making a character in a game visible belongs to this case, you just need to modify a single property which probably is a Boolean value and return. The second type is a task that can't be simply implemented as a blocking function call in a single-thread context. For example, making a character fading in during a period of time is the second case. Because you need to render the character, and during the fading period, there are other running tasks need to handle as well. So unless this task is spawn to be executed in a separate thread, you can't just do all the fading process in a single function then returns to the caller when the task is complete. Otherwise what you get is just a freeze on the screen. To properly model this behavior, you usually need an additional "update" function to modify the alpha property of the character according to how much time has elapsed each frame when the update function is being called. This way of addressing the second type tasks can be witnessed everywhere such tasks are encountered.


Now here comes the problem. Simple things that involves only processing of a series of tasks of type one just become complicated when some tasks are replaced by tasks of 2nd type. To illustrate my point, suppose we're writing a command line program that logs in to a server. And we demonstrate the process in lua-like pseudo codes.


    var success, user_id, access_token = platform_login(device_id)
    if (~success) return
    var success, , game_server_ip = platform_login(user_id, access_token)


int x= 5