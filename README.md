# DISCLAIMER

# Modifying Guild Wars 2 through any third party software is not supported by
# ArenaNet nor by any of its partners.

# You are using this addon at your own risk.

# gw2anticamerasmooth (Anti Camera Smooth)

Disables the mouse camera interpolation (smoothing) when on foot.

## Installation

Download the latest Release gw2anticamerasmooth.dll and place it in your addons
directory, then enable it in Nexus.

## Features

It does what it says on the tin. Don't like the smoothing? Just turn this on.

It's been stable for the year and a half I've been using it without any changes,
so I ported it to Nexus API and released it. I don't expect to need to make any
further changes unless ANet radically alters camera code in some way or Nexus
changes its loader API.

## Is it safe to use?

You use it at your own risk. Refer to the official
[Third Party Program Policy][tppp].

[tppp]: https://help.guildwars2.com/hc/en-us/articles/360013625034-Policy-Third-Party-Programs

On a technical level, this just looks for a particular bit of code that loads a
smoothing mode enum value in the camera handling, and sets it to a mode that
performs no interpolation. This has some noticeable artifacts, but dramatically
improves camera mouse responsiveness overall. It does not currently impact
mount camera and probably never will due to how the camera can impact mount
behavior.

# To ArenaNet / Contact

You can reach me at furyhunter600@gmail.com.

# License

gw2anticamerasmooth's releases are made available under the terms of the Creative
Commons Attribution-NonCommercial-NoDerivatives 4.0 International license. See
LICENSE.txt for details.

Source code is not available, per ArenaNet's guidelines for client modifications
made from reverse engineering.
