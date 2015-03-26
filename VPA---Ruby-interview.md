# Ruby concepts

- Module vs Classes
- Iterator usage cases
- Common practices
 - Method Missing
 - Duck Typing
 - Proc vs Lambda
 - String vs Symbols
- Scoping

## Module vs Classes

- Key differences among them?
- What's the difference among `extend` and `include`

## Iterator usage cases

- How can I do to remove elements with a given condition in an array?
- Given this `Array`:
```ruby
people = [{:name => "John", :age => 20}, {:name => "Williams", :age => 19}, {:name => "Peter", :age => 30},{:name => "John", :age => 34}]
```
I want to return an array of people with distinct name, regardless the age they have.

## Common practices
### Proc vs Lambda

- Given this code
```ruby
lam = lambda { |name,age| puts "Hello #{name} your age is #{age}" }
pro = Proc.new { |name,age| puts "Hello #{name} your age is #{age}" }
```
Which one will fail?
```ruby
lam.call
pro.call
```

- Could you mention, at least, one difference among them?

### Missing method

- Can you indicate pros and cons to this practice?

### String vs Symbols

- Which one has better performance? Why?