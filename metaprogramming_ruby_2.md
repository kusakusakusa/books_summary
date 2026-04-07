# Metaprogramming Ruby 2 - Paolo Perrotta

"Methods"
""Objects that share the same class also share the same methods, so the methods must be stored in the class, not the object.""
"objects of the same class share methods but don't share instance variables."
"Modules"
"superclass of Class is Module—which"
"You can even refer to a constant by its path, as you'd do with a file."
"Module.constants returns all the top-level constants in the current program, including class names:"
"module M
class C
module M2
Module.nesting    # => [M::C::M2, M::C, M]
end
end
end"
"The Rake Example"
"To prevent clashes, Rake switched to defining those classes inside a Rake module:"
"Rake maintained compatibility with older build files for a while. It did so by providing a command-line option named classic-namespace that loaded an additional source file."
"Task = Rake::Task
FileTask = Rake::FileTask
FileCreationTask = Rake::FileCreationTask"
"both Task and Rake::Task ended up referencing the same instance of Class,"
"Fixing the clash between your Text class and Action Mailer's Text module is as easy as wrapping your class in a Namespace"
"Using load, however, has a side effect. The motd.rb file probably defines variables and classes. Although variables fall out of scope when the file has finished loading, constants don't."
"If you load a file this way, Ruby creates an anonymous module, uses that module as a Namespace to contain all the constants from motd.rb, and then destroys the module."
"Method Lookup"
"moving from the class into its superclass, then into the superclass's superclass, and so on, until you reach BasicObject, the root of the Ruby class hierarchy. The path of classes you just traversed is the ancestors chain"
"Modules and Lookup"
"every time you include or prepend a module: if that module is already in the chain, Ruby silently ignores the second inclusion. As a result, a module can appear only once in the same chain of ancestors."
"The Kernel"
"Methods such as print are actually private instance methods of module Kernel:"
"Every line of Ruby is always executed inside an object, so you can call the instance methods in Kernel from anywhere. This gives you the illusion that print is a language keyword, when it's actually a method."
"Private methods are governed by a single simple rule: you cannot call a private method with an explicit receiver. In other words, every time you call a private method, it must be on the implicit receiver—self."
"The Top Level"
"As soon as you start a Ruby program, you're sitting within an object named main that the Ruby interpreter created for you. This object is sometimes called the top-level context, because it's the object you're in when you're at the top level of the call stack:"
"Refinements"
"modifying classes this way is that the changes are global: from the moment the previous code is executed, every String in the system gets the changes. If the change is an incompatible Monkeypatch (Monkeypatch), you might break some unrelated code—as"
"Spell: Refinement. Begin by writing a module and calling refine inside the module definition:"
"Refinements are similar to Monkeypatches, but they're not global. A Refinement is active in only two places: the refine block itself and the code starting from the place where you call using until the end of the module (if you're in a module definition) or the end of the file (if you're at the top level)"
"class MyClass
def my_method
\"original my_method()\"
end
def another_method
my_method
end
end
module MyClassRefinement
refine MyClass do
def my_method
\"refined my_method()\"
end
end
end
using MyClassRefinement
MyClass.new.my_method       # =>  \"refined my_method()\"
MyClass.new.another_method  # =>  \"original my_method()\""
"you can call refine in a regular module, but you cannot call it in a class, even if a class is itself a module."
"metaprogramming methods such as methods and ancestors ignore Refinements altogether."
"method_missing"
"method_missing does for a living. It's like an object's dead-letter office, the place where unknown messages eventually end up (and the place where NoMethodErrors come from)."
"It doesn't need to define methods that just read data, because those methods are Ghost Methods. Instead, it can just define the methods that need specific code, like star."
"if GitHub added a new field to gists (say, lines_count), Ghee would support calls to Ghee::API::Gists#lines_count without any changes to its source code,"
"respond_to_missing?"
"If you specifically ask a Computer whether it responds to a Ghost Method, it will flat-out lie:"
"Fortunately, Ruby provides a clean mechanism to make respond_to? aware of Ghost Methods.
respond_to? calls a method named respond_to_missing? that is supposed to return true if a method is a Ghost Method."
"const_missing"
"Blank Slates"
"This problem crops up with Dynamic Proxies (Dynamic Proxy). When the name of a Ghost Method clashes with the name of a real, inherited method, the latter wins."
"If you don't specify a superclass, your classes inherit by default from Object, which is itself a subclass of BasicObject. If you want a Blank Slate (Blank Slate), you can inherit directly from BasicObject instead."
"remove a method from a class by using either Module#undef_method or Module#remove_method."
"drastic undef_method removes any method, including the inherited ones."
"kinder remove_method removes the method from the receiver, but it leaves inherited methods alone."
"BasicObject doesn't have a respond_to? method. (respond_to? is a method of BasicObject's subclass Object.)"
"The Basics of Blocks"
"Within a method, you can ask Ruby whether the current call includes a block. You can do that with the Kernel#block_given? method:
def a_method
return yield if block_given?
'no block'
end"
"a block is not just a floating piece of code. You can't run code in a vacuum. When code runs, it needs an environment: local variables, instance variables, self…."
"Because these entities are basically names bound to objects, you can call them the bindings for short."
"def my_method
x = \"Goodbye\"
yield(\"cruel\")
end
x = \"Hello\"
my_method {|y| \"#{x}, #{y} world\" } # => \"Hello, cruel world\""
"the code in the block sees the x that was around when the block was defined, not the method's x, which is not visible at all in the block."
"Changing Scope"
"v1 = 1
class MyClass
v2 = 2
local_variables    # => [:v2]
def my_method
v3 = 3
local_variables
end
local_variables    # => [:v2]
end
obj = MyClass.new
obj.my_method        # => [:v3]
obj.my_method        # => [:v3]
local_variables      # => [:v1, :obj]"
"Scope Gates"
"There are exactly three places where a program leaves the previous scope behind and opens a new one:
Class definitions
Module definitions
Methods"
"where your program changes scope—the spots marked by class, module, and def. But what if you want to pass a variable through one of these spots? This question takes you back to blocks."
"Flattening the Scope"
"Look at the class Scope Gate first. You can't pass my_var through it, but you can replace class with something else that is not a Scope Gate: a method call."
"Class.new is a perfect replacement for class."
"use Module#define_method:"
"instance_eval()"
"The block is evaluated with the receiver as self, so it can access the receiver's private methods and instance variables,"
"the block that you pass to instance_eval can still see the bindings from the place where it's defined,"
"can call the block that you pass to instance_eval a Spell: Context Probe, because it's like a snippet of code that you dip inside an object to do something in there."
"instance_eval has a slightly more flexible twin brother named instance_exec that allows you to pass arguments to the block."
"instance variables depend on self, so when instance_eval switches self to the receiver, all the instance variables in the caller fall out of scope."
"Clean Rooms"
"A Clean Room is just an environment where you can evaluate your blocks."
"the ideal Clean Room doesn't have many methods or instance variables, because the names of those methods and instance variables could clash with the names in the environment that the block comes from."
"Callable Objects"
"There are at least three other places in Ruby where you can package code:
In a proc, which is basically a block turned object
In a lambda, which is a slight variation on a proc
In a method"
"Proc Objects"
"A Proc is a block that has been turned into an object."
"The & Operator"
"In most cases, you execute the block right there in the method, using yield. In two cases, yield is not enough:
You want to pass the block to another method (or even another block).
You want to convert the block to a Proc."
"def math(a, b)
yield(a, b)
end
def do_math(a, b, &operation)
math(a, b, &operation)
end
do_math(2, 3) {|x, y| x * y}  # => 6"
"object. The real meaning of the & is this: "I want to take the block that is passed to this method and turn it into a Proc." Just drop the &, and you'll be left with a Proc again:"
"Proc#lambda? method to check whether the Proc is a lambda.)"
"two differences between procs and lambdas. One has to do with the return keyword, and the other concerns the checking of arguments."
"Rather than return from the proc, it returns from the scope where the proc itself was defined:"
"in general, lambdas tend to be less tolerant than procs (and regular blocks) when it comes to arguments."
"If there are too many arguments, a proc drops the excess arguments. If there are too few arguments, it assigns nil to the missing arguments."
"Method Objects"
"object = MyClass.new(1)
m = object.method :my_method
m.call"
"A Method object is similar to a block or a lambda. Indeed, you can convert a Method to a Proc by calling Method#to_proc, and you can convert a block to a method with define_method."
"A Method object is similar to a block or a lambda. Indeed, you can convert a Method to a Proc by calling Method#to_proc, and you can convert a block to a method with define_method."
"lambda is evaluated in the scope it's defined in (it's a closure, remember?), while a Method is evaluated in the scope of its object."
"Unbound Methods"
"turn a Method into an UnboundMethod by calling Method#unbind. You can also get an UnboundMethod directly by calling Module#instance_method,"
"generate a normal method that you can call. You do that by binding the UnboundMethod to an object with UnboundMethod#bind."
"UnboundMethods that come from a class can only be bound to objects of the same class (or a subclass), while UnboundMethods that come from a module have no such limitation"
"also bind an UnboundMethod by passing it to Module#define_method,"
"Ruby has no uninclude method, so you cannot remove Loadable from your ancestors once you have included it. Active Support works around this problem with a single line of code:"
"module Loadable
def self.exclude_from(base)
base.class_eval { define_method(:load, Kernel.instance_method(:load)) }
end"
"This trick is an example of the power of UnboundMethods, but it's also a contrived solution to a very specific problem—a solution that leaves you with a confusing chain of ancestors that contains three load methods, two of which are identical to each other (Kernel#load and MyClass#load), and two of which are never called (Kernel#load and Loadable#load). It's probably good policy not to try this kind of class hacking at home."
"evaluated in the context of an Object that acts as a Clean Room. The instance variables in the setups and events are instance variables of the Clean Room rather than top-level instance variables. Because each event runs in its own Clean Room, events cannot share instance variables."
"Class Macros (Class Macro) (methods that modify classes)"
"How can you open the class if you don't know its name? You need some way other than the class keyword to change the current class. Enter the class_eval method."
"instance_eval only changes self, while class_eval changes both self and the current class.
(This is not the whole truth: instance_eval also changes the current class, but you'll have to wait for Singleton Classes and instance_eval(), to learn how exactly."
"class opens a new scope, losing sight of the current bindings, while class_eval has a Flat Scope"
"class opens a new scope, losing sight of the current bindings, while class_eval has a Flat Scope"
"Spell: Class Instance Variable."
"Class Instance Variable can be accessed only by the class itself—not by an instance or by a subclass."
"Class variables are different from Class Instance Variables because they can be accessed by subclasses and by regular instance methods. (In that respect, they're more similar to Java's static fields.)"
"class variables don't really belong to classes—they belong to class hierarchies. Because @@v is defined in the context of main, it belongs to main's class Object…and to all the descendants of Object. MyClass inherits from Object, so it ends up sharing the same class variable."
"That's really what class methods are: they're Singleton Methods of a class."
"Mimic Methods (Mimic Method),"
"method such as attr_accessor is called a Spell: Class Macro."
"Singleton Classes and Method Lookup"
"If Ruby can't find the method in the singleton class, then it goes up the ancestors chain, ending in the superclass of the singleton class—which is the object's class. From there, everything is business as usual."
"Singleton Classes and Inheritance"
"If you ever find a practical use for singleton classes of singleton classes, let the world know."
""The superclass of the singleton class is the singleton class of the superclass. It's easy.""
"that thanks to this arrangement, you can call a class method on a subclass:"
"method lookup starts in #D and goes up to #D's superclass #C, where it finds the method."
"This last syntax acknowledges the singleton class explicitly,"
"In class_eval(), you learned that instance_eval changes self, and class_eval changes both self and the current class. However, instance_eval also changes the current class; it changes it to the singleton class of the receiver."
"Class Attributes"
"class MyClass; end
class Class
attr_accessor :b
end
MyClass.b = 42
MyClass.b      # => 42"
"class MyClass
class << self
attr_accessor :c
end
end
MyClass.c = 'It works!'
MyClass.c               # => \"It works!\""
""when a class includes a module, it gets the module's instance methods—not the class methods. Class methods stay out of reach, in the module's singleton class.""
"First, define my_method as a regular instance method of MyModule. Then include the module in the singleton class of MyClass."
"my_method is an instance method of the singleton class of MyClass. As such, my_method is also a class method of MyClass. This technique is called a Spell: Class Extension."
"module MyModule
def my_method; 'hello'; end
end
obj = Object.new
class << obj
include MyModule
end
obj.my_method            # => \"hello\"
obj.singleton_methods    # => [:my_method]"
"Object#extend is simply a shortcut that includes a module in the receiver's singleton class."
"(Ruby also has an alias keyword, which is an alternative to Module#alias_method. It can be useful if you want to alias a method at the top level, where Module#alias_method is not available.)"
"  def require_with_record(file)
$requires << file if caller[1] =~ /rake2thor:/
require_without_record file
end
alias_method :require_without_record, :require
alias_method :require, :require_with_record"
"One downside of Around Aliases is that they pollute your classes with one additional method name."
"You should never load an Around Alias twice, unless you want to end up with an exception when you call the method."
"Fixnum#+. When you write 1 + 1, the parser internally converts it to 1.+(1)."
"Binding is a whole scope packaged as an object."
"can think of Binding objects as "purer" forms of closures than blocks because these objects contain a scope but don't contain code."
"evaluate code in the captured scope by passing the Binding as an additional argument to eval:"
"Ruby also provides a predefined constant named TOPLEVEL_BINDING, which is just a Binding of the top-level scope."
"Also, Ruby won't report a syntax error in a String of Code until that string is evaluated, potentially resulting in brittle programs that fail unexpectedly at runtime."
"difficult to track which strings come from where."
"Tainted Objects and Safe Levels"
"set a safe level (which you can do by assigning a value to the $SAFE global variable), you disallow certain potentially dangerous operations."
"safe level of 4 that didn't even allow you to exit the program freely. For various reasons, this extreme safe level turned out to be not as secure as people assumed it would be, so it has been removed in Ruby 2.1."
"By using safe levels carefully, you can write a controlled environment for eval. Such an environment is called a Spell: Sandbox."
"ERB standard library is the default Ruby template system. This library is a Code Processor (Code Processor) that you can use to embed Ruby into any file,"
"Otherwise, ERB builds a quick Sandbox (Sandbox): it makes sure that the global safe level is exactly what the user asked for and also uses a Proc as a Clean Room (Clean Room) to execute the code in a separate scope. (Note that the new value of $SAFE applies only inside the Proc. Contrary to what happens with other global variables, the Ruby interpreter takes care to reset $SAFE to its former value after the call.)"
"safe level of 2 or higher prevents you from using load with a tainted filename."
"Hook Methods"
"Class#inherited is called a Spell: Hook Method"
"module VCR
module Normalizers
module Body
def self.included(klass)
klass.extend ClassMethods
end
module ClassMethods
def body_from(hash_or_string)
# ..."
"When Request includes Body, it triggers a chain of events:
Ruby calls the included hook on Body.
The hook turns back to Request and extends it with the ClassMethods module.
The extend method includes the methods from ClassMethods in the Request's singleton class."
"As a result, body_from and other instance methods get mixed into the singleton class of Request, effectively becoming class methods of Request."
"ClassMethods-plus-hook"
"CheckedAttributes defines attr_checked as a class method on its includers:"
"run_load_hooks,"
"What would happen if both modules used the include-and-extend trick?"
"When Ruby calls SecondLevelModule.included, the base parameter is not BaseClass, but FirstLevelModule. As a result, the methods in SecondLevelModule::
ClassMethods become class methods on FirstLevelModule—which is not what we wanted."
"Distressingly, the code above made the entire system less flexible; it forced Rails to distinguish first-level modules from other modules, and each module had to know whether it was supposed to be first-level. (To make things clumsier, Rails couldn't call Module#include directly, because it was a private method—so it had to use a Dynamic Dispatch (Dynamic Dispatch) instead. Recent rubies made include public, but we're talking ancient history here.)"
"ActiveSupport::Concern encapsulates the include-and-extend trick and fixes the problem of chained inclusions."
"ActiveSupport::Concern encapsulates the include-and-extend trick and fixes the problem of chained inclusions."
"important difference between append_features and included: included is a Hook Method that is normally empty, and it exists only in case you want to override it. By contrast, append_features is where the real inclusion happens. append_features checks whether the included module is already in the includer's chain of ancestors, and if it's not, it adds the module to the chain."
"module M
def self.append_features(base); end
end
class C
include M
end
C.ancestors   # => [C, Object, Kernel, BasicObject]"
"append_features is an instance method on Concern, so it becomes a class method on modules that extend Concern."
"basic idea is simple: never include a concern in another concern."
"self is the concern, and base is the module that is including it, which might or might not be a concern itself."
"self is the concern, and base is the module that is including it, which might or might not be a concern itself."
"check whether your includer is itself a concern. If it has an @_dependencies Class Variable, then you know it is a concern."
"check whether your includer is itself a concern. If it has an @_dependencies Class Variable, then you know it is a concern."
"instead of adding yourself to your includer's chain of ancestors, you just add yourself to its list of dependencies, and you return false to signal that no inclusion actually happened."
"software design is not a "get it right the first time" affair."
"Instead of using aliases to wrap additional functionality around greet, you can just redefine greet in a separate module and include that module instead:"
"resist the temptation to be too clever in your code. Ask yourself whether there is a simpler way to reach your goal than metaprogramming. If the answer is no, then go forth and metaprogram the heck out of your problem. In many cases, however, you'll find that a more straightforward OOP approach does the job just as well."
