**All** user scripts are classes that must meet the following criteria to be recognized and usable by [DataShop](DataShop, it's Photoshop for your data!):

1. Must inherit one of parent script classes and be placed within the appropriate folder for that class.
2. The class should be named ds_user_script. (this allows additional custom classes to not be parsed by [DataShop's](DataShop, it's Photoshop for your data!) importer)

Further criteria are defined for each class of of user script:

* **Operation User Scripts:**  
The class should override the operation function:  

        def operation(self, DataOut, DataIn, Meta):  

    **DataOut:** A managed list for appending ScriptIOData to be imported into DataShop upon script completion.  
    **DataIn:** A managed list containing ScriptIOData supplied by DataShop to the user script.  
    **Meta:** A dictionary containing optional user settings (from DataShop) as well as specific reserved keys for communicating with DataShop before/during/after user script completion.

    The operation() function is the entry-point function for operation user scripts. Any and all additional user functionality should be contained within or called from this function.

---

**User Settings:** 
DataShop provides a high level API for defining user settings in a user script. User settings are defined by overwriting the parent dictionary settings:

    settings = {'Key1': SettingsObject1, 'Key2': SettingsObject2, ..}

Where ['Key1', 'Key2', ..] are strings containing the arbitrary name of the setting and [SettingsObject1, SettingsObject2, ..] are instances of a [SettingsObject](SettingsObject) class.

If user settings are defined in the user script, a modal dialog box containing all these settings will appear in DataShop immediately before the script is added to the process queue.

The results of this dialog (or default values if the dialog is skipped) are contained in the Meta dictionary passed to the entry-point function at run time. These can be accessed using:

    val = Meta['Key1']