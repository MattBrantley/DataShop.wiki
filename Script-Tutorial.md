**All** user scripts are classes that must meet the following criteria to be recognized and usable by [DataShop](DataShop, it's Photoshop for your data!):

1. Must inherit one of parent script classes and be placed within the appropriate folder for that class.
2. The class should be named ds_user_script. (this allows additional custom classes to not be parsed by DataShop's importer)

---

Further criteria are defined for each class of of user script:

* **Operation User Scripts:**  
The class should override the operation function:  

        def operation(self, DataOut, DataIn, Meta):  

    **DataOut:** A managed list for appending ScriptIOData to be imported into DataShop upon script completion.  
    **DataIn:** A managed list containing ScriptIOData supplied by DataShop to the user script.  
    **Meta:** A dictionary containing optional user settings (from DataShop) as well as specific reserved keys for communicating with DataShop before/during/after user script completion.