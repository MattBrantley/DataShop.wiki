The following SettingsObject classes are available to user scripts in DataShop:

* **IntegerSettingsObject:**

    Constructor:

    ```python
    IntegerSettingsObject(minimum=**int, maximum=**int, default=**int)
    ```

    Methods:


    ```python
    setMinimum(self, int) #Sets the minimum value
    ```

    ```python
    setMaximum(self, int) #Sets the maximum value
    ```

    ```python
    setDefault(self, int) #Sets the default value
    ```

* **RingSettingsObject:**

    Constructor:

    ```python
    RingSettingsObject()
    ```

    Methods:

    ```python
    addSelection(self, str) #Adds a selection string to menu
    ```

    ```python
    setDefault(self, int) #Sets the default selection string index
    ```

* **FloatSettingsObject:**

    Constructor:

    ```python
    FloatSettingsObject(minimum=**float, maximum=**float, default=**float, decimals=**int)
    ```

    Methods:

    ```python
    setMinimum(self, float) #Sets the minimum value
    ```

    ```python
    setMaximum(self, float) #Sets the maximum value
    ```

    ```python
    setDefault(self, float) #Sets the default value
    ```

    ```python
    setDecimals(self, int) #Sets the maximum precision (numbers after decimal)
    ```

* **BoolSettingsObject:**

    Constructor:

    ```python
    BoolSettingsObject(default=**bool)
    ```

    Methods:

    ```python
    setDefault(self, bool) #Sets the default state (True or False)
    ```