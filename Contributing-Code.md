# Want to submit code to the Demo Data project? Awesome!
Here's how to get started:
1. Fork this repo and then clone to your local dev env
2. in the root directory run `virtualenv venv` to setup your virtualenvironment
3. `. venv/bin/activate`
4. `pip install --editable .` This creates an editable working copy of the demo data
    * Your virtualenv needs to have setuptools installed to do this step. You may need to run `pip install setuptools` if this step fails

You now have a local copy of code you can hack on.

## Housekeeping
1. Never work on `master`, branch from `develop`
2. Document your function calls
3. Unit testing will get your code in faster (Though no unit tests actually exist yet)