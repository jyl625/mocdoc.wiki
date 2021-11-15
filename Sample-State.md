###### [back to Home...](https://github.com/jyl625/mocdoc/wiki)

# Sample State

```js
{
  entities: {
    providers: {
      1: {
        id: 1,
        npi: 1234567890,
        firstName: "Jane",
        lastName: "Doe",
        degree: "MD",
        education: "David Geffen School of Medicine at UCLA",
        address: "757 Westwood Plaza, Los Angeles, CA 90095"
      },
      2: {
        id: 2,
        npi: 0987654321,
        firstName: "John",
        lastName: "Doe",
        degree: "DO",
        education: "Kaiser Permanente Bernard J Tyson School of Medicine",
        address: "4760 Sunset Blvd, Los Angeles, CA 90027"
      },
    },
    appointments: {
      1: {
        id: 1,
        appointmentTime: "2021-11-15T21:00:00.000Z",
        providerId: 1
      },
      2: {
        id: 2,
        appointmentTime: "2021-11-15T21:30:00.000Z",
        providerId: 1
      },
      3: {
        id: 3,
        appointmentTime: "2021-11-15T21:30:00.000Z",
        providerId: 2
      }
    },
    reviews: {

    },
    specialties: {

    },
    providersSpecialties: {

    },
    insurances: {

    },
    providersInsurances: {

    }
  },
  session: {
    currentUser: 1
  },
  ui: {
    modal: true/false,
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    signUpForm: ["Please type a name.", "Oops! Try a valid date.", "Please enter a valid email"]
  } 
}

```