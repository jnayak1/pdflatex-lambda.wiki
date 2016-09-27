GitHub Repo:
- https://github.com/jnayak1/pdflatex-lambda

TeX cli:
- command line interface for compiling tex files


Texcaller:
- Interface to TeX cli
- Written in C
- Provides interface for python to the TeX cli
- https://vog.github.io/texcaller/
- Provides error handling 

How to get around escaping Unicode sequences in python:
- https://vog.github.io/texcaller/group__python.html

How to create executable for Lambda
- http://stackoverflow.com/questions/37219169/how-to-run-binary-like-pdflatex-on-aws-lambda?answertab=votes#tab-top

How to add pip/python packages to Lambda
- http://docs.aws.amazon.com/lambda/latest/dg/with-s3-example-deployment-pkg.html#with-s3-example-deployment-pkg-python

Use temporary directories for any intermediates
- http://stackoverflow.com/questions/19683123/compile-latex-from-python 

pdflatex vs pdftex
- http://tex.stackexchange.com/questions/41031/whats-the-difference-between-pdftex-and-pdflatex 


Lambda reference architectures:
- http://www.allthingsdistributed.com/2016/06/aws-lambda-serverless-reference-architectures.html 


Reference Architecture not using API Gateway.
- Client uploads file to s3
- s3 triggers an event
- Lambda function handles event
- Lambda function posts file to s3
- Issue is that client doesn’t get a response with the file
- They have to request it from s3 after lambda has posted it there?

Possible solution (not AWS reference):
- Client posts to s3 (or wherever)
- Client sends URL of the file to API gateway
- API gateway triggers lambda
- Lambda posts file to s3 (or wherever)
- Lambda returns URL
- API gateway responds to client with the the URL of where the pdf is
	
Talked to Jeff
- Just s3, like the one lambda reference architecture

Portable version of TeXLive:
https://www.tug.org/texlive/doc/texlive-en/texlive-en.html#x1-420004.2
http://tex.stackexchange.com/questions/289206/what-is-meant-by-a-portable-tex-live-installation
http://tex.stackexchange.com/questions/329986/small-portable-linux-version-of-texlive  
- Portable version is 4.6 GB!!
- 2.0GB of this is docs
- 1.7GB of this is fonts

Lambda Price Calculator:
- https://s3.amazonaws.com/lambda-tools/pricing-calculator.html 
- Price depends on (memory and execution time) * # of requests
- Pay for resources used
- Don’t pay for down time

How to see what files a package downloads and where they are:
http://stackoverflow.com/questions/104055/how-to-list-the-contents-of-a-package-using-yum 

Yum python api:
http://stackoverflow.com/questions/18357048/python-with-yum-api-installing-package 
- Pro: Elegantly installs yum packages with python
- Con: downloads package over internet, slow
- Requires sudo

Installing with a package’s tar.gz:
https://www.youtube.com/watch?v=njqib0fzE9c 
http://askubuntu.com/questions/25961/how-do-i-install-a-tar-gz-or-tar-bz2-file
- Pro: Fast, no internet needed
- For each package
- tar xfvz package.tar.gz
  * Unzips tar
- cd package
- ./configure
  * Creates machine specific configuration files
- make
  * Complies programs
- sudo make install
  * Moves files to place it needs to be on computer
- Unzip tar, configure installation, install, move files to proper place
- We can do the first 4 commands on EC2 instances, load to github
- Just run sudo make install on Lambda for each package
- Except we don’t have sudo on Lambda apparently…
  * Need to figure out a way around this

Pretty much what we are doing but in different languages and different packages:
http://stackoverflow.com/questions/38416424/how-to-package-sox-binary-with-mp3-support-for-a-nodejs-aws-lambda-function-with 
https://medium.com/@gigq/using-swift-in-aws-lambda-6e2a67a27e03#.45n2zjk7s 

