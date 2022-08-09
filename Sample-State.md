``` js
{
    entities: {
        users: {
            1: {
                id: 1,
                first_name: "Freddy",
                last_name: "Rendon",
                email: "FreddyRendon@io.com"
            },
            2: {
                id: 2,
                first_name: "Martin",
                last_name: "Garrix",
                email: "MartinGarrix@io.com"
            },
            3: {
                id: 3,
                first_name: "test1",
                last_name: "test2",
                email: "test1test2@io.com"
            }
        },
        events: {
            1: {
                id: 1,
                host_id: 2,
                event_name: "Electric Zoo Festival",
                description: "This is the biggest festival of the year in NYC.",
                category_id: 1,
                event_start_date: 2022-09-02,
                event_end_date: 2022-09-04,
                event_start_time: 15:00:00,
                event_end_time: 23:00:00,
            },
            2: {
                id: 2,
                host_id: 1,
                title: "New York Yankees",
                description: "Dont miss out on this ultimate rivalry Boston Red Sox vs The New York Yankees",
                category_id: 2,
                event_start_date: 2022-09-02,
                event_end_date: 2022-09-02,
                event_start_time: 18:00:00,
                event_end_time: 20:00:00,            },
            3: {
                id: 3,
                host_id: 3,
                title: "Korean BBQ",
                description: "Bringing an AYCE (All You Can Eat) K-BBQ experience",
                category_id: 3,
                event_start_date: 2022-09-02,
                event_end_date: 2022-09-02,
                event_start_time: 12:00:00,
                event_end_time: 23:00:00,
            }
        },
        registrations: {
            1: {
                id: 1,
                user_id: 2,
                event_id: 1
            },
            2: {
                id: 2,
                user_id: 1,
                event_id: 2
            },
            3: {
                id: 3,
                user_id: 3,
                event_id: 3
            }

        },
        likes: {
            1: {
                id: 1,
                user_id: 2,
                event_id: 2
            },
            2: {
                id: 2,
                user_id: 1,
                event_id: 2
            },
            3: {
                id: 3,
                user_id: 3,
                event_id: 1
            }
        },
        categories: {
            1: {
                id: 1, 
                category: "music"
            },
            2: {
                id: 2,
                category: "sports"
            },
            3: {
                id: 3,
                category: "food"
            }
        }
    },
    ui: {
        loading: true/false,
}