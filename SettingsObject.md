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

* **RingSettingsObject:**

    Constructor:

    ```python
    FloatSettingsObject(minimum=**double, maximum=**double, default=**double, decimals=**int)
    ```

    Methods:

    ```python
    setMinimum(self, double) #Sets the minimum value
    ```

    ```python
    setMaximum(self, double) #Sets the maximum value
    ```

    ```python
    setDefault(self, double) #Sets the default value
    ```

    ```python
    setDecimals(self, int) #Sets the maximum precision (numbers after decimal)
    ```