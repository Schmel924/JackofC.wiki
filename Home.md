Welcome to the JackofC wiki!

As it says
Wikis provide a place in your repository to lay out the roadmap of your project, show the current status, and document software better, together.

Uh-uh.


# Ready
Right now i have interface for what i call "Character module" including character class, skill class, inventory class, empty item class, and redundant text_log and text_output

# Next step
I don't want to work on more definitions for "Character module", so right now i'm gonna leave it as is (only interfaces yeah) and switch to "locations module".

# Not-Ready
In my mind game is divided in several modules
  + Interface (menu, I\O, etc)
  + Locations (descriptions, map, specific actions, properties)
  + File using (saves, loading tons of text, and premade characters, pictures, etc)
  + Actions (Every foocking whatever) it will use and be used by interface menus, locations, characters and maybe smth else

#CrossPlatforming
I'm looking at crossplatforming, last time i checked it worked in Linux too, however there was a problem with makefile searching for mingw libs.  Right now i hope i workaround this by ifeq'ing makefile.   
However i wasn't able to check this version of makefile in linux enviroment, so who knows?    
Also linux g++ show a lot more errors with Wall and Wextra enabled. Should look at them more closely...

# SDL  
I'm gonna leave file using and I\O to SDL, however i think about curses realisation too...

