# Initial Set up

* clone the repo
> $ git clone https://github.com/chingu-voyage4/Toucans-Team-3.git
* switch to development branch
> $ git checkout development

# When you start working on something

* create a new branch that’s based on the development branch
> $ git checkout -b <NAMEOFBRANCH>
* sample
> $ git checkout -b style/pink-buttons
* this is where you code if you forgot to create a branch and already started coding if you haven’t committed yet
> $ git stash

> $ git checkout -b feature/rubber-duck-cta

> $ git stash pop
* if you already committed
> $git push origin development:fix/your-smart-fix
* delete development branch and get it back again pure
> $ git checkout master

> $ git branch -D development

> $ git fetch

> $ git checkout development

> $ git checkout fix/your-smart-fix

# Naming branches

bug/fixed-all-caps

feature/giant-duck-modal

refactor/add-prop-types

style/everything-is-black

# Commit titles

* Capitalize the first letter
* Keep it short and clear
* Sample
> $ git commit -m “Fix routes priority"
* If you have more to say, use the commit body
* Sample
> $ git commit -m “My commit title” -m “My commit body message”

# Push commits

* start from the branch you were working on
> $ git checkout development

> $ git pull

> $ git checkout fix/my-branch

> $ git merge development

(via @Jon)
