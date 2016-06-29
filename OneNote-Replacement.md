When I moved from Windows to a Mac, it became necessary to replace OneNote.  I am doing it with a combination of EMACS, Org mode, GNUS, Finder and of course annals.

## Whiteboard

One thing I need is a way to track projects that are active, in-design, being discussed etc.  

The way I am doing this is by adding a project tag to the annals.org (C-c C-q `org-set-tags-command`) with a priority for the project state.

To see the projects, use (`annals-projects`) which will list the projects.

Still working on grouping the projects.

## Tracking emails

I use Outlook for email but they are deleted after 90 days.  I am dragging emails to the proper annals folder using Finder.  Use (`org-attach-reveal`) to pop up a Finder window in the attachment dir for the current org file.  Requires the ATTACH_DIR property to be set.

Use (`annals-gnus-group`) to see a sane list of emails in the folder.  

Still working on how not to delete the GNUS group.

## Meeting notes
Dragging the meeting from Outlook to Finder creates an .ics file.  Running https://github.com/m0smith/dotfiles/blob/master/bin/ics2org.awk will convert it into a .org file.  

Still need to automate there conversion
Still need to format the invitees better

Reference

Trying https://github.com/simonthum/ical2org
