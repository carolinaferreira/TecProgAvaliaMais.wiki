#AvaliaMais - STYLESHEET

<a name="summary1"></a>
<a name="summary2"></a>
<a name="summary3"></a>
<a name="summary4"></a>
<a name="summary5"></a>
<a name="summary6"></a>
<a name="summary7"></a>
<a name="summary8"></a>

### DEFAULT STYLE PROGRAMMING
### SUMARY
1. [Class, Functions and Variables Declarations](#head1)<br />
2. [Indent Style, braces and operators](#head2)<br />
3. [Methods](#head3)<br />
4. [Routes](#head4)<br />
5. [Header Style](#head5)<br />
6. [Comments](#head6)<br />
7. [Exceptions](#head7)<br />
8. [Good habits](#head8)<br />
9. [Blank Lines](#head9)<br />


<a name="head1"></a>
## 1. Class, Functions and Variables Declarations:
###### [Summary](#summary1)

For declaration:
### 1.1. UpperCamelCase:** this change the first letter should be upper case obligatorily, normally used in the statements:
Class name
Name Of Enums
Name Interfaces
```ruby
class CompanyDenunciation < ActiveRecord::Base
end
```
```ruby
class Evaluation < ActiveRecord::Base
end
```
```ruby
class Topic < ActiveRecord::Base
end
```
### 1.2. Snake Case:** Since this is the difference that with snake case letters, and is used in the statements:
Attributes
```ruby
	has_many :company_denunciations
	has_many :topic_comments
	has_many :company_denunciations
```

### 1.3. There should always be a line break after the class declaration, and before the end of the class (the last end) .
```ruby
class CommentsController < ApplicationController

	def create
		comment = Comment.create(comment_params)
		redirect_to Topic.find(params[:comment][:topic_id])
	end

	def edit
		comment = Comment.find(params[:comment][:comment_id])
		edit_comment_params(comment)
		redirect_to Topic.find(comment.topic_id)
	end

	def destroy
		comment = Comment.find(params[:format])
		topic = comment.topic_id
		comment.denunciations.delete_all
		comment.destroy
		redirect_to Topic.find(topic)
	end
	

	private
		def comment_params
			params[:comment].permit(:description, :user_id, :topic_id)
		end

		def edit_comment_params(comment)
			comment.update_attributes(:description => params[:comment][:new_description])
		End

end	
```
### 1.4. Never abbreviate the names, they help to know what’s happening in the code, even when the name become large.
#### Wrong
```ruby
@total_ev
@company_att
```
#### Right
```ruby
@total_evaluations
@company_attributes
```
### 1.5. There’s no case to use variables like ‘i’ or ‘j’. All variables must have an association to its context, like the following example (using an each-do):
```ruby
def update_company_user(companies)
  		companies.each do |company|
  			company.update_attributes(authenticated: false)
  		end	
  	end
```
### 1.6. There should always be a space before and after the inheritance. 
Example: CreateUsers < ActiveRecord::Migration

<a name="head2"></a>
## 2. Indent Style, braces and operators:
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
```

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
```


<a name="head3"></a>
## 3. Methods:
###### [Summary](#summary3)

* Methods must be written in Snake Case all in lower case.<br />
```ruby
def vote_params
```

<a name="head4"></a>
## 4. Routes:
###### [Summary](#summary4)

* Types of routes must stay together, and ordered by name.
```ruby
#company
  		get  '/company/new' => 'companies#new', as: ‘new_company’
  		get  '/company/:id' => 'companies#show', as:'show_company'
 		post '/company/new' => 'companies#create', as: 'create_company'
  		post 'company/edit' => 'companies#edit', as: 'edit_company'
  		post '/company/update' => 'companies#update', as: 'update_company'
```

<a name="head5"></a>
## 5. Header Style:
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
```


<a name="head6"></a>
## 6. Comments:
###### [Summary](#summary6)

* Comments only in English and must be started in lower case 
* Quick comments must use  a simple ‘#’ (just for comments in a single line).
* Those comments that are bigger than a single line must use '=begin' to start and '=end' to finish. 
* The lines that begin and end the comments should not have a comments at it, and the content of comment must have an tabulation regarding the ‘=begin’ and ‘=end’


<a name="head7"></a>
## 7. Exceptions:
###### [Summary](#summary7)

* Exception handling is used to prevent possible errors that may appear on the user's face. Exceptions in this project if its implementation is necessary, will be implemented in the same way as in ruby on rails using: begin, end and rescue.

<a name="head8"></a>
## 8. Good habits:
###### [Summary](#summary8)

* Every variable must be initialized and they should be declared when they will be used
* Every if statement must have an additional else statement

<a name="head9"></a>
## 9. Blank Lines:
###### [Summary](#summary8)

* The first line in the class should be blank line;

Example: 
```ruby
class QuestionsController < ApplicationController

  # Checks for user logged in.
  before_action :authenticate_use
  before_action :authenticate_admin, only: [ :new, :create, :edit, :destroy, :update ]
[...]
```

* The penultimate line before the last "end" should be blank;

Example:
```ruby
[...]

  private

  # Name: question_params.
  # Objective:
  # Parameters: year, area, number, enunciation, reference, image, right_answer,
  #             alternatives attributes identifier, alternatives attributes letter,
  #             alternatives attributes description.
  # Return: nothing.

  def question_params
    params.require(:question).permit(:year,:area,:number,:enunciation,:reference,:image,:right_answer,
    :alternatives_attributes => [:id, :letter, :description])
  end

end
```

* The first line in the method should be blank line.

Example:
```ruby
  # Name: upload_questions.
  # Objective: this method updates the questions.
  # Parameters: questions file.
  # Return: redirects to the questions page.

  def upload_questions

    uploaded_file = params[:questions_file]
    raise Exception if uploaded_file.nil?
    file_content = uploaded_file.read
    Parser.read_questions(file_content)
    flash[:success] = "Questões armazenadas com sucesso."

    return redirect_to questions_path

  end
```

* If the method is short there must be a blank line after the start and a blank line before the " end".

Example:
```ruby
  # Name: index.
  # Objective: this method organizes issues per year and number.
  # Parameters: year and number.
  # Return: questions.

  def index

    @questions = Question.all.order(:year, :number)
    return @questions

  end
```

* If the method is long before and after the "return" must be a blank line to make explicit the function returns:

Example:
```ruby
  # Name: recommended.
  # Objective: this method instantiates allocates the questions by classification in area.
  # Parameters: don't have parameters.
  # Return: questions.

  def recommended

    areas = ["ciências da natureza e suas tecnologias",
             "ciências humanas e suas tecnologias",
             "linguagens, códigos e suas tecnologias",
             "matemática e suas tecnologias"]
    @questions = []
    areas.each do |area|
      classification = current_user.classification(area)
      @questions = @questions | instance_eval("Question.#{classification}_questions('#{area}')")
    end
    @questions = @questions.select { |q| !current_user.accepted_questions.include? q.id }

    return @questions

  end
```