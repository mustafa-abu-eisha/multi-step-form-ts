# Frontend Mentor - Multi-step form solution

This is a solution to the [Multi-step form challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/multistep-form-YVAnSdqQBJ).

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Users should be able to:

- Complete each step of the sequence
- Go back to a previous step to update their selections
- See a summary of their selections on the final step and confirm their order
- View the optimal layout for the interface depending on their device's screen size
- See hover and focus states for all interactive elements on the page
- Receive form validation messages if:
  - A field has been missed
  - The email address is not formatted correctly
  - A step is submitted, but no selection has been made

### Screenshot

|                                             Info Step                                             |                                             Plans Step                                              |
| :-----------------------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------------------------: |
| <img src="./docs/screenshots/info-step-screenshot.png" width="100%" alt="Info Step Screenshot" /> | <img src="./docs/screenshots/plans-step-screenshot.png" width="100%" alt="Plans Step Screenshot" /> |

|                                              Add-ons Step                                              |                                              Summary Step                                               |
| :----------------------------------------------------------------------------------------------------: | :-----------------------------------------------------------------------------------------------------: |
| <img src="./docs/screenshots/addons-step-screenshot.png" width="100%" alt="Add-ons Step Screenshot" /> | <img src="./docs/screenshots/summary-step-screenshot.png" width="100%" alt="Summary Step Screenshot" /> |

|                                               Submission Step                                                |
| :----------------------------------------------------------------------------------------------------------: |
| <img src="./docs/screenshots/submission-step-screenshot.png" width="50%" alt="Submission Step Screenshot" /> |

### Links

- [GitHub Repository](https://github.com/mustafa-abu-eisha/multi-step-form-ts)
- [Live Demo](https://multi-step-form-ts-live.pages.dev/)

## My process

### Built with

- Semantic HTML5 markup
- Mobile-first workflow
- [React](https://reactjs.org/) - UI library
- [TypeScript](https://www.typescriptlang.org/) - Typed JavaScript
- [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS framework
- [Vite](https://vitejs.dev/) - Frontend build tool
- [Cloudflare Pages](https://pages.cloudflare.com/) - Deployment and hosting

### What I learned

Building this multi-step form with TypeScript and Tailwind CSS reinforced structured form state modeling, step-by-step validation, and clean UI transitions:

- **Typed multi-step state and billing models:** Using union types (such as `"monthly" | "yearly"`) and explicit interfaces for user info, selected plan, and add-ons kept data consistent across steps and the final summary.
- **Step validation and navigation flow:** Validating required inputs, email formatting, and selection states before advancing—while allowing users to step backward or jump back from the summary—made the workflow predictable.
- **Responsive layout with Tailwind CSS:** Adapting the step sidebar, form cards, and bottom navigation controls across mobile and desktop viewports kept spacing and interactive states consistent.

```tsx
type BillingCycle = "monthly" | "yearly";

export interface PaymentInfoTypes {
  userInfo: UserInfoTypes;
  planName: string;
  paymentSystem: BillingCycle;
  addOns: AddOnsTypes[];
}
```

### Continued development

In future iterations, I plan to focus on:

- Refining form accessibility (such as ARIA attributes, error announcements, and keyboard navigation between steps).

- Exploring schema-based validation patterns for larger multi-step workflows.

- Adding tests covering step transitions, validation error states, and monthly/yearly total calculations.

### Useful resources

- [React Documentation](https://react.dev/) - Helpful for managing component state and step transitions cleanly.
- [TypeScript Handbook](https://www.typescriptlang.org/docs/) - Useful reference for typing form state, props, and validation helpers.
- [Tailwind CSS Documentation](https://tailwindcss.com/docs) - Great reference for responsive layouts, spacing, and interactive states.

## Author

- [Frontend Mentor Profile](https://www.frontendmentor.io/profile/mustafa-abu-eisha)
- [GitHub Profile](https://github.com/mustafa-abu-eisha)
- [LinkedIn Profile](https://www.linkedin.com/in/mustafaabueisha)

## Acknowledgments

Thanks to Frontend Mentor for providing realistic design challenges that help improve frontend development skills through hands-on practice.
