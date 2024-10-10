## GitHub Personal Access Tokens (PAT)

As of August 13, 2021, GitHub has discontinued the use of password authentication, and instead requires token-based authentication. 
Below, you can find information on setting up and managing Personal Access Tokens.
 

1. [Creating a PAT](https://docs.github.com/en/github/authenticating-to-github/keeping-your-account-and-data-secure/creating-a-personal-access-token)

2. [Storing PAT credentials in R](https://usethis.r-lib.org/articles/git-credentials.html). 
Full details in the link. But in short, run this line as is in R. When prompted, enter the new PAT. 
 ```
 gitcreds::gitcreds_set()
 ```