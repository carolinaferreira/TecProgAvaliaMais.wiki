#AvaliaMais - STYLESHEET

<a name="summary1"></a>
<a name="summary2"></a>
<a name="summary3"></a>
<a name="summary4"></a>
<a name="summary5"></a>
<a name="summary6"></a>
<a name="summary7"></a>

## DEFAULT STYLE PROGRAMMING
### SUMARY
1. [Class, Functions and Variables Declarations](#head1)<br />
2. [Indent Style, braces and operators](#head2)<br />
3. [Methods](#head3)<br />
4. [Routes](#head4)<br />
5. [Header Style](#head5)<br />
6. [Comments](#head6)<br />
7. [Exceptions](#head7)<br />
8. [Good habits](#head8)<br />



<a name="head1"></a>
### 1. Class, Functions and Variables Declarations:
###### [Summary](#summary1)
<p></p>

<a name="head2"></a>
### 2. Indent Style, braces and operators:
###### [Summary](#summary2)

* The use of braces in ruby is optional, though it might not be used in the project. In operators, all of then ‘(‘ , ‘{‘, ‘[‘, ‘=’, ‘<’, ‘-’, ‘+’ don’t use space before and after the parameter.

```ruby
def update
    @vote = Vote.new(vote_params)
    @vote.question_id = params[:question_id]
    @vote.option_id = params[:vote][:option_id]

    if @vote.save
      redirect_to "/questions/#{@vote.question_id}/results" 
    end 

 end
```ruby

* To better read and understand the code, the use of two spaces for instructions that are related will be adopted as the standard of indentation. Each line will have a limit of 120 characters to be used.
```ruby

class ParsersController < ApplicationController

	def upload
		document = params[:document]
		if document
			File.open(Rails.root.join('public', 'csv', 'file.csv'), 'wb') do |file|
				file.write(document.read)
			end
			Parser.save_data('public/csv/file.csv')
			redirect_to 'http://0.0.0.0:3000/'
		else
			redirect_to 'http://0.0.0.0:3000/parsers'
		end
	end
	
end
```ruby


<a name="head3"></a>
### 3. Methods:
###### [Summary](#summary3)

* Methods must be written in Snake Case all in lower case.

<a name="head4"></a>
### 4. Routes:
###### [Summary](#summary4)

* Types of routes must stay together, and ordered by name.
```ruby
#company
  		get  '/company/new' => 'companies#new', as: ‘new_company’
  		get  '/company/:id' => 'companies#show', as:'show_company'
 		post '/company/new' => 'companies#create', as: 'create_company'
  		post 'company/edit' => 'companies#edit', as: 'edit_company'
  		post '/company/update' => 'companies#update', as: 'update_company'
```ruby


<a name="head5"></a>
### 5. Header Style:
###### [Summary](#summary5)

* There should always be the filename;
* There should always be the purpose of this file;
* There should always be the project name;
* There should always be the college name.

```ruby
# Class: comments_controller.rb.
# Purpose: ??????.
# Avalia Mais.
# FGA - Universidade de Brasíilia UnB.
```ruby


<a name="head6"></a>
### 6. Comments:
###### [Summary](#summary6)

* Comments only in English and must be started in lower case 
* Quick comments must use  a simple ‘#’ (just for comments in a single line).
* Those comments that are bigger than a single line must use '=begin' to start and '=end' to finish. 
* The lines that begin and end the comments should not have a comments at it, and the content of comment must have an tabulation regarding the ‘=begin’ and ‘=end’


<a name="head7"></a>
### 7. Exceptions:
###### [Summary](#summary7)

* Exception handling is used to prevent possible errors that may appear on the user's face. Exceptions in this project if its implementation is necessary, will be implemented in the same way as in ruby on rails using: begin, end and rescue.

<a name="head8"></a>
### 8. Good habits:
###### [Summary](#summary8)

* Every variable must be initialized and they should be declared when they will be used
Every if statement must have an additional else statement

