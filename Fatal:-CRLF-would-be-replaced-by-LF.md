This is a common problem just before you are about to commit a fantastic new feature addition to the repo.

Wonderfully captured by [Luis Toubes](https://toub.es/2012/05/28/fatal-crlf-would-be-replaced-by-lf/):

![Fatal: CRLF](https://github.com/paddlr/paddlr/blob/master/docs/images/Fatal%20CRLF.png)

The solution that has worked for me over extensive 12 week experience is:

`git config --global core.autocrlf false`

With thanks to [Stack Overflow](https://stackoverflow.com/questions/20168639/git-commit-get-fatal-error-fatal-crlf-would-be-replaced-by-lf-in).