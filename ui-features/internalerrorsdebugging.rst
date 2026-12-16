.. index::
  Debugging; Improved Internal Error handling
  Debugging; Logs to assist with debugging mods and Ares

Internal Errors / Debugging
~~~~~~~~~~~~~~~~~~~~~~~~~~~

When an Internal Error occurs, the :file:`except.txt` file that is produced has
been modified so as to output more information that is both relevant to mod
authors, and also relevant to us, the developers, when debugging the changes and
additions introduced by :game:`Ares`.

:file:`except.txt` is saved in a timestamped subfolder of :file:`debug`
called :file:`snapshot-YYYYMMDD-HHMMSS`.

:game:`Ares` will give you the option to produce a crash dump file to assist in
determining the cause of the error. This file will be stored as :file:`extcrashdump.dmp`
in the same snapshot folder. Note that the crash dump file is very large and
may only be readable by the :game:`Ares` developers.

If you have turned on debug logging (see :doc:`Command Line Arguments
</ui-features/commandlinearguments>` and :ref:`Debug Logging <debug-logging>`)
then the game will produce a :file:`debug.log` file in the :file:`debug`
folder. A copy is saved as :file:`debug.YYYYMMDD-HHMMSS.log` when the log is closed.
The log file may contain useful information for helping diagnose
problems with your mod or :game:`Ares` itself.

In the event of an Internal Error, :game:`Ares` can sometimes tell you what
caused the error. For example:

.. image:: /images/crash0.png
  :alt: Screenshot of an Ares Internal Error dialog showing the cause of an
    Internal Error
  :align: center

Here, :game:`Ares` can determine what caused the error.

.. image:: /images/crash1.png
  :alt: Screenshot of an Ares Internal Error dialog showing an unsolved Internal
    Error
  :align: center

Here, the error cannot be figured out - :game:`Ares` offers to create a full
crash report.

.. image:: /images/crash2.png
  :alt: Screenshot of an Ares Internal Error dialog after recording an Internal
    Error
  :align: center

The crash report has been generated. :game:`Ares` will close after showing this
message.

Some potential errors may now be triggered when loading rather than waiting for
the error to crop up in game. Critical errors occur always, less critical errors
occur only if you have used the :doc:`-STRICT command line argument
</ui-features/commandlinearguments>`.

.. versionadded:: 0.1
