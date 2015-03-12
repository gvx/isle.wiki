## Fibonacci and `range`
```lua
fib = do
	if $1 < 2
		return 1
	end
	$0(--$1) + $0(--$1)
end

for i in range(3, 9, step=2)
	puts("fib({i})={fib(i)}")
end
```
Output:
```
fib(3)=3
fib(5)=8
fib(7)=21
fib(9)=55
```

## Object orientation — sort of

```lua
class = do
	do
		for 'parent constructor' in args($-2)
			apply('parent constructor', $-1)
		end
		$-1
	end
end

Bird = class(do
    fly = do
        puts("*flies away*")
    end
end)

Duck = class(Bird, do
    quack = do
        puts("*quacks*")
    end
end)

donald = Duck()
donald.fly
donald.quack
```
Output:
```
*flies away*
*quacks*
```