# 🌓 Dark Theme Setup

## 1️⃣ Why Should Dark Theme Be Applied in the First Launcher Activity?

- Android does **not** automatically remember the last theme used after a force close or restart.
- If the theme is only applied in a Fragment, the app will start with the **default theme first**, then change once the Fragment is opened.
- **Solution:** Set the theme in `MainActivity` (or the first launcher Activity) to ensure a consistent UI experience.

### **Code Implementation:**

```kotlin
class MainActivity : AppCompatActivity() {
    private val themeViewModel: ThemeViewModel by viewModels {
        ViewModelFactory.getInstance(this)
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        lifecycleScope.launch {
            themeViewModel.isDarkTheme.observe(this@MainActivity) { isDarkMode ->
                AppCompatDelegate.setDefaultNightMode(
                    if (isDarkMode) AppCompatDelegate.MODE_NIGHT_YES
                    else AppCompatDelegate.MODE_NIGHT_NO
                )
            }
        }

        setContentView(R.layout.activity_main)
    }
}
```

## 2️⃣ Why Is This Not Redundant? (ProfileFragment vs. MainActivity)

- **MainActivity** ensures that the correct theme is applied **when the app starts**.
- **ProfileFragment** allows users to change the theme dynamically.
- **Both have different responsibilities**, and this prevents theme flickering or incorrect UI rendering.

### **Code Implementation:**

```kotlin
class ProfileFragment : Fragment(R.layout.fragment_profile) {
    private val themeViewModel: ThemeViewModel by viewModels {
        ViewModelFactory.getInstance(requireContext())
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        val switchTheme = view.findViewById<SwitchCompat>(R.id.switchTheme)
        
        themeViewModel.isDarkTheme.observe(viewLifecycleOwner) { isDarkMode ->
            switchTheme.isChecked = isDarkMode
        }

        switchTheme.setOnCheckedChangeListener { _, isChecked ->
            themeViewModel.setDarkTheme(isChecked)
        }
    }
}
```

## 3️⃣ Why Not Put This in a BaseActivity?

- Not all activities may need to handle the theme logic.
- A **BaseActivity** should only contain logic shared across all activities.
- **MainActivity is the best place** because it is the entry point of the app.

🚀 **This setup ensures a clean, modular, and efficient theme handling!**

