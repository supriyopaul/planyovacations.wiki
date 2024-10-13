# Requirements

## Overview:
The aim is to create a calendar app that helps users optimize their leave and vacation days without requiring a login. The app will allow users to efficiently plan their leaves based on public holidays, weekends, and personal preferences, and suggest optimal days to take off to maximize time away from work.

## Features:

### 1. **Default Calendar View**:
   - Upon loading the app, a default calendar will display the current date to the next 365 days.
   - Users can modify the start date, which will reset the 365-day range. The start date can only be within 365 days from today.

### 2. **Workweek Customization**:
   - Users can choose their workweek structure:
     - 4-day workweek
     - 5-day workweek
     - 6-day workweek
   - Weekends will be highlighted in **light gray**.
   - Users can choose to hide weekends if desired.

### 3. **Public Holidays**:
   - Users can manually mark public holidays on the calendar, which will appear in **blue**.
   - Alternatively, users can load public holiday lists for their region or by providing their country name.

### 4. **Planned Leaves**:
   - Users can mark planned leaves, specifying the reason for each leave. These dates will be colored in **orange**.
   - **Half-day leaves** are supported, in which case the date will be **half-orange**.

### 5. **Leave Balance**:
   - Users can input their total leave balance, specifying the number of days they are entitled to take off.

### 6. **Preferred Vacation Periods**:
   - Users can highlight **preferred vacation periods** in **green**, whether for specific weeks or months.
   - Users can mark **unpreferred periods** in **red** if they wish to avoid taking leaves during that time.

### 7. **Automatic Leave Suggestions**:
   - The app will suggest optimal dates to take leave, focusing on maximizing the user's time off.
   - Example: If a public holiday falls on a Thursday, the app will suggest taking the adjacent Friday off to create a long weekend. These suggestions will be marked in **purple**.
   - Example 2: If Thursday is a holiday and the Thursday a week before is also a holiday, the previous friday and Monday, Tuesday, Wednesday and the friday after the second Thursday is a suggested days to take offs which will make a longer vacation of 11 days.
   - Example 3: If I have already taken a leave on a Monday and there is an upcoming public holiday on a Thursday, I'll be suggested to take the subsequent Tuesday, Wednesday and Friday off to make it an extended week off. 
   - Users can lock the suggested leave dates, turning them **dark blue**, or reject the suggestions, turning the date **red**, and triggering a revision of the suggestion list.
   - Suggestions will aim to distribute leave days evenly across the year, aligning with both the user’s preferred and unpreffered periods (for taking offs), take the remaining leave balance into account.

### 8. **Export Options**:
   - Users can export a **color-coded calendar** for printing.
   - Alternatively, users can export a list of suggested leave dates for easy reference.

### 9. **Backup and Restore**:
   - Since no login is required, users will have the option to back up their preferences and settings by exporting them (e.g., as a JSON file).
   - Users can restore this data by importing the backup on the same or a different device.

## Additional Considerations:
   - **Dark Mode**: An optional dark mode for a more comfortable user experience in low-light environments.
   - **Import from Other Calendars**: Allow users to import events from personal calendars (Google Calendar, Outlook, etc.) to avoid scheduling conflicts.
   - **Reminders & Notifications**: Users can opt in to receive notifications about upcoming planned leaves or suggested leave dates.
   - **Multi-User Support (Optional)**: Provide an option for storing data locally, or offer an optional login for those who wish to sync their data across multiple devices.

---

