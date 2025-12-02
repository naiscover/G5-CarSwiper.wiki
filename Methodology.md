## Methodology
We built CarSwiper using React because we wanted the app to feel snappy and responsive, just like a normal mobile app. The project is structured using a component-based design, which keeps the code clean and allows us to reuse parts of the interface (like the buttons and cards) easily.

To handle the logic, we relied heavily on React Hooks. We used useState to track things like which car is currently on screen and whether the filter menu is open. We also used useMemo for the search filters—this ensures that when a user selects "SUVs" or "Electric," the app sorts through the data instantly without causing any lag. Finally, for the navigation, we used React Router. This allows users to switch between the profile, swiper, and confirmation pages instantly without the browser ever needing to refresh.

## Collaboration & Workflow
Since this was a group assignment. Here is how we managed the work:

Real-Time Coding with VS Code Live Share: Instead of just pushing code back and forth on GitHub blindly, we used the VS Code Live Share extension for our main coding sessions. This allowed us to edit the same files simultaneously—kind of like Google Docs for code. It was beneficial to work on separate pages of the app simultaneously while being able to help each other.

Task Division & Scheduling: We split the development tasks based on our strengths. Two members focused on the coding of the project and making sure the app was working, and another focused on slides and documentation. We set aside specific blocks of time during the week to sync up, ensuring we made consistent progress despite our different class schedules.

Communication: We used Microsoft Teams for formal meetings, file sharing, and keeping track of our work. However, for quick questions or instant updates, we used an Instagram group chat to keep things moving fast.