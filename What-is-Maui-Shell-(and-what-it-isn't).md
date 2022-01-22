# Overview

The objective of Maui Shell is to deploy a convergent desktop shell with different form factors, from mobile phones and tablets to desktop computers. Maui Shell will adapt to various form factors, and there’s no need for multiple versions targeting different form factors. This blog post will cover some details of the shell design and architecture.

Maui Shell is a convergent shell for desktops, tablets, and phones.

Maui Shell is composed of two parts:

Cask is the shell container and elements templates, such as panels, popups, cards, etc.
Zpace is the composer, which is the layout and places the windows or surfaces into the Cask container.

***

## What Maui Shell is

Maui Shell is a convergent shell for desktops, tablets, and phones.

## What Maui Shell is not

Maui Shell **is not a Linux distribution**. 

Maui Shell is a convergent (read: adaptable to multiple form factors) desktop shell (read: interchangeable definition to refer to the graphical workspace of an operating system, not referring to the desktop form factor specifically or exclusively; also see “[Paper paradigm](https://en.wikipedia.org/wiki/Desktop_metaphor#Paper_paradigm)).

A ‘desktop shell’ is but one of the components of a desktop environment (read: an implementation of the [desktop metaphor](https://en.wikipedia.org/wiki/Desktop_metaphor) made of a bundle of programs running on top of a computer [operating system](https://en.wikipedia.org/wiki/Operating_system) that shares a standard [graphical user interface](https://en.wikipedia.org/wiki/Graphical_user_interface)).

Not to be confused with a Unix shell (read: command-line [interpreter](https://en.wikipedia.org/wiki/Interpreter_(computing)) or [shell](https://en.wikipedia.org/wiki/Shell_(computing)) that provides a command-line [user interface](https://en.wikipedia.org/wiki/User_interface) for [Unix-like](https://en.wikipedia.org/wiki/Unix-like) [operating systems](https://en.wikipedia.org/wiki/Operating_system), i.e., Bash; and not to be confused with the shell scripting language (read: A **shell script** is a [computer program](https://en.wikipedia.org/wiki/Computer_program) designed to be run by the [Unix shell](https://en.wikipedia.org/wiki/Unix_shell), a [command-line interpreter](https://en.wikipedia.org/wiki/Command-line_interpreter).)