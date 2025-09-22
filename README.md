# Code Conventions for C/C++ Code

## Line Length Limit
Code length is limited up to maximum 100 characters per line (tab counts for 4 spaces). 
The guild line as comment below is exactly 100 characters long. If code length in one line exceeds it, line break rules are applied.
```c++
//--------//--------//--------//--------//-------#//--------//--------//--------//--------//-------#
```

## Line break rules
### Vertical Alignment for Brackets
Opening and closing brackets pair should be aligned vertically if the brackets is not in single line.
Commas in the brackets pair located on the same indentation levels with the brackets when line breaks.
```c++

//	curly brackets for class declaration
struct Foo
{
	...
};

void func_with_few_params(int param)
{
	...
}

//	brackets are aligned vertically. 
void func_with_many_params
(	int param1, double const* const param2, std::vector< vector<double> > const& param3
,	int param4, double const* const param5, std::vector< vector<double> > const& param6
,	double* arr_out, std::size_t& arr_size_out
)
{
	...
}

void func(int, double) 
{
	//	curly brackets for array 
	int mat3x3[]
	=	{	1, 2, 3
		,	4, 5, 6
		,	7, 8, 9
		};

	//	operator() 
	func2
	(	param1, param2, param3, param4, param5
	,	param6, param7, param8, param9, param10
	);

	auto lambda_short_capture_f
	=	[a, &b]()
		{
			...
		};

	//	lambda capture []
	auto lambda_with_lenghy_capture_f
	=	[	capture1, &capture2, capture_value = capture3
		, 	capture_object = Class_as_Object{a, b, c}
		]
		()
		{
			...
		};
}


//	angle brackets pair has the same line break rules.
template
<	class T1, class T2
,	class _T3 
	= 	std::conditional_t
		<	std::is_const<T1>::value || std::is_const<T2>::value
		,	std::remove_const
			<	std::remove_volatile
				<	T1
				>
			>
		,	std::conditional_t
			<	std::is_same<T1, T2>::value
			,	std::remove_reference_t<T1>
			,	T2
			>
		>
>
auto template_func(T1 t1, T2&& t2)-> _T3
{
	...
}

```

## Spacing with Special Keywords

```c++
/* 	No space between  
	for, (else) if, while, switch to opening bracket. 
*/
for(;;)
{
	...
}

if(condition1)
{
	...
}
else if(condition2)
{
	...
}
```

```c++
/*	indentation about 'for' statement. 
	
	for(decl;  cond;  update)
	{
	}

	After semi-colon inside brackets, add 2 spaces unless next statement is empty.
*/
for(int a = 0;  a < 10;  ++a)
{
	...
}

for(int a = 10;  a-- > 0;)
{
	...
}
```

## Space Rules for Nested Brackets 

```c++
/*	No space right after opening bracket and right before closing bracket if there is no nested brackets inside.
*/
fn1(a, b, c);
std::initializer_list<int> L{1, 2, 3};

/*	Nested parentheses spacing: Add one space per nesting level towards the outer brackets (maximum 3 levels)
*/
max_tap(   h(  g( f(1, a, b), f2() ), g2(p, q)  )   );

/*	But brackets with no content are not considered as leveled.
*/
foo(bar());
Foo{Bar{}};

/*	If nested brackets exceed level 3, line break rules are applied.
*/
f5
(	f4
	(    f3(   f2(  f1( f0(1, a) )  )   )
	)
,	t0, t1
);
```

## Specifiers

"const", "constexpr", "volatile" keywords are located after root type.

```c++
int const a = 0;  // equivalent to "const int a = 0"
float const* const b = nullptr;  // equivalent to "const float* const b = nullptr"

int volatile c = 0;  // equivalent to "volatile int c = 0"
float volatile* const d = nullptr;  // equivalent to "volatile float* const d = nullptr"
```

"static" and "inline" keywords are located before root type.

```c++
static int const a = 0; 
static float const* const b = nullptr;  

inline int constexpr c = 0;  
inline static float volatile* constexpr d = nullptr; 
```

## Return Type of Functions
Always use trailing return type (from C++11) when writing functions except when the return type is void.

```c++
auto foo(int a)-> int
{
	int res = a;

	...

	return res;
}

void void_returning(double d, int& res)
{
	...
}
```

Prefer to explicitly specify function return types when possible.

```c++
auto func1(int param1, int param2)-> double;

template<class A, class B>
auto template_func(A a, B b)-> decltype(std::declval<A>() + std::declval<B>());

//	cannot determine return type after function signature. 
template<typename T>
auto func_with_unknown_returns(T value) 
{
	if constexpr(std::is_integral_v<T>)
		return value * 2; 
	else if constexpr(std::is_floating_point_v<T>)
		return value / 2.0;
    else
		return std::string("non-numeric");
}
```

## Naming

Names of class member functions and variables start with "_" (underbar) when they are not "public".
Static functions and variables start with a capital letter while non-static member functions and variables in a class start with a lower case.
However, as an exception, when the capital letter would be 'I', use lowercase 'i' instead, and capital 'I' is forbidden.
```c++
class Foo
{
public:
	Foo(std::string);

	void bar(int);
	auto bar2(double, double) const-> std::string;

	static auto Lon(double, double const*)-> std::vector<double>;

	static std::size_t constexpr Static_value = 10;

protected:
	int _var1;
	
	void _func1();

private:
	int _var2;

	auto _func2(int)-> std::string;

public:
	double const& var;

	//	An exception rule for capital I
	static auto is_valid(float val)-> bool;
};
```
