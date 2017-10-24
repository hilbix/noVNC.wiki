## Committer Requirements:

- **Respect**: Be respectful of project users and contributors (even if
  they are not being respectful).

- **Attribution/Licenses**: do not include code with unclear licenses or
  that is incompatible with the existing project licenses. Cite any third
  party code in the commit, in code comments, and the project documentation.


## Committer Expectations:

- **Support the community**: provide feedback for issue reports and
  mailinglist questions (https://groups.google.com/forum/#!forum/novnc).

- **Pull requests**: Review pull requests and give feedback to help the
  submitter improve the proposed changes. Merge pull requests once they are
  of high quality and align with project goals/vision.

- **Collaborate**: for non-obvious changes seek review/input from other
  team members.

- **Support upstream**: noVNC and websockify are used by other projects with
  large user bases (e.g. OpenStack, ThinLinc). Try not to make changes that
  break upstream projects, or if you must make breaking changes make sure it
  is well documented and give plenty of warning.

- **Testing**: test noVNC and websockify with multiple browsers. Test
  websockify with python 2.4 - 3.X. Additionally, you are encoraged to write
  automated unit tests using Mocha -- see [[Testing]] 


## Code Commit (and pull request) Checklist

The general rule is *Do the work up front to make code changes
understandable/maintainable to anyone who may be reviewing/accepting/fixing
the changes*.

- **Code style**: match the current coding style of the file(s) you are
  working on.

- **Modular**: keep the code modular. Do not violate API, modularity, and
  logical layering of the project. See
  [Modules API](https://github.com/novnc/noVNC/blob/master/docs/API.md). For
  example, DOM manipulation should be limited to `include/webutil.js` and
  `include/ui.js`.

- **Commit size**: each commit should represent a single logical change to the
  code base. A pull request or push can have multiple commits that represent a
  larger collection of functionality, but each commit should represent just
  one change if possible. Each commit should also be functional (i.e. pass
  testing) so that reverting and bisecting is possible.

- **Commit Message Header**: use a short (less than 70 characters) and
  descriptive first line for the commit. The first line should also refer to
  issues fixed.

- **Commit Message Body**: a full explanation of the change including:
 - why the change was made
 - any additional information that is not covered by the inline comments that
   would be needed by an amateur developer to understand the change.
 - how the change was tested
 - cite any third party code including the license and the original location
   and author