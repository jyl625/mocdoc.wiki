###### [back to Home...](https://github.com/jyl625/mocdoc/wiki)

# Sample State

```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "email@email.com",
        sessionToken: "$2a$12$TXdpy35UmLPJtrkzbDsaSe/csv5qLRrtGZfad5lwxhrKaD2rK9m22",
        firstName: "John",
        lastName: "Doe",
        dateOfBirth: "2000-01-01",
        insuranceId: 1,
        appointments: [1, 3],
        reviews: [1] 
      }
    },
    providers: {
      1: {
        id: 1,
        npi: 1234567890,
        firstName: "Jane",
        lastName: "Doe",
        degree: "MD",
        education: "David Geffen School of Medicine at UCLA",
        address: "757 Westwood Plaza, Los Angeles, CA 90095",
        appointments: [1, 2],
        specialties: [1, 2],
        insurances: [1, 2]
      },
      2: {
        id: 2,
        npi: 0987654321,
        firstName: "John",
        lastName: "Dorian",
        degree: "DO",
        education: "Kaiser Permanente Bernard J Tyson School of Medicine",
        address: "4760 Sunset Blvd, Los Angeles, CA 90027",
        appointments: [3],
        specialties: [1],
        insurances: [1, 2]
      },
    },
    appointments: {
      1: {
        id: 1,
        appointmentTime: "2021-11-01T17:00:00.000Z",
        providerId: 1
      },
      2: {
        id: 2,
        appointmentTime: "2021-11-01T17:30:00.000Z",
        providerId: 1
      },
      3: {
        id: 3,
        appointmentTime: "2021-11-15T17:00:00.000Z",
        providerId: 2
      }
    },
    reviews: {
      1: {
        id: 1,
        appointmentId: 1,
        overallRating: 5,
        bedsideMannerRating: 5,
        waitTimeRating: 5,
        body: "Excellent bedside manner. Did not wait."
      },
      2: {
        id: 2,
        appointmentId: 2,
        overallRating: 4,
        bedsideMannerRating: 5,
        waitTimeRating: 3,
        body: "Excellent bedside manner. Average wait time."
      }
    },
    specialties: {
      1: {
        id: 1,
        specialtyName: "Internal Medicine"
      },
      2: {
        id: 2,
        specialtyName: "Family Practice"
      }
    },
    insurances: {
      1: {
        id: 1,
        hiosId: 80046,
        carrier: "Blue Shield of California",
        planId: "70285CA8060001",
        plan: "Silver 70 Trio HMO"
      },
      2: {
        id: 2,
        hiosId: 80046,
        carrier: "Blue Shield of California",
        planId: "70285CA1270001",
        plan: "Gold 80 PPO"
      }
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