Welcome to the expansion-lts wiki!

# What is this repository?
This is a repository meant to help provide long term service for the different versions of Expansion. Long term service seeks to provide bugfixes and other necessary changes to older versions of Expansion without the need to update your own Expansion project.

# What gets backported?
* **Bugfixes** - Any bugfixes that are made, without porting in refactors as much as possible.
* **Missing animations** - Animations that aren't present in the LTS version that is present in latter versions.
* **Tests** - Any TODO tests that were not present in previous versions.
* **pret upstream** - changes from pret will pulled on a case by case basis.
<!---
Notes from Alex:

I wouldn't port any tests unless they are part of a bugfix
ideally the workflow should be as simple as possible to prevent burn out
`new bugfix in expansion -> merge into the LTS branch -> wait for next bugfix`
with tests you will have to scan each PR because they are added randomly and we don't mention that tests were added because it's a given


alternatively you could just copy the whole test folder once per month 
--->

Anything outside this scope will be backported at the maintainers' discretion.

# What does the timeline look like for LTS?
A new version of Expansion will be added for LTS every 5 minor versions. An LTS version will be serviced for up to three years (roughly 15 minor versions), at which point it will be sunset. Kindly reference the image below.

<img width="976" height="293" alt="Screen Shot 2025-08-30 at 1 00 12 AM" src="https://github.com/user-attachments/assets/87bdef5e-8a98-46ed-8fa7-023304b46fe7" />


# Who the hell are you?
Maintainers:
- ruby.raven on Discord
- iriv24 on Discord