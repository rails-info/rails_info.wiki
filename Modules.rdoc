= 1) Request the Web interface

Just start your Rails 3 application server and request the following page in your browser.

  http://localhost:3001/rails/info

= 2) Custom Exception Stack Trace View

Add the following line at the top of your ApplicationController to replace the standard stack trace view by a customized version which displays the code snippet for each file of the stack trace inline:

  include RailsInfo::Controller::ExceptionDiagnostics

Make sure that you're not already calling rescue_from Exception after the include.

Consider those sporadic Ruby segmentation faults mentioned above when you include this line ;-)

= 3) RSpec Log

Write the result of an rspec command to log/rspec.log

  bundle exec rspec spec/whatever_you_want > log/rspec.log

Run your rails development server if not already started and request the following page:

  http://localhost:3000/rails/info/logs/test/rspec