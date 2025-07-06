# Input & Output Format

## Input (frontend $\to$ solver)

#### Assumptions
* Same duration for every slot
* Blocks contain consecutive time slots (without breaks like lunch etc.)
* The order of time slots in a block is chronological
* The list of Blocks is sorted chronological
* `info` fields are *not* used in the solver (only for debugging or output)
* `constraint_labels` are unique respectively
* All IDs are unique respectively **IDs are changed from strings to int in [#15](https://github.com/Die-KoMa/ak-plan-optimierung/pull/15)**
* `participants.preferences` contains only the AKs with non-zero preferences. For AKs not contained, a zero preference is assumed
* The Aks scheduled in `scheduled_aks` do not violate any of the given contstraints.

#### Notes
* `info` fields may contain more information than specified here
* `room_constraints` allow to model constraints by an AK or by a participant on the location of the scheduled AKs, e.g.
    * Participant X can only visit AKs in accessible rooms
    * AK Y needs a beamer
* `fulfilled_room_contraints` models the met constraints for a room, e.g.
    * Room has a beamer, is accessible, ...
* `time_constraints` allow to model constraints by an AK or by a participant on the time of the scheduled AKs, e.g.
    * Reso AK may only be scheduled before DATE/TIME X
    * Participant X arrives on the 3rd day
* `fulfilled_time_contraints` models the met constraints for timeslots e.g.
    * Timeslot is suitable for reso AKs, ..
* Properties of an AK may be stored in the `properties` field
* `capacity` can be `-1` to denote unbounded capacity
* timeslot ids are ordered chronologically, i.e., timeslot with id `x` is before timeslot with id `y` iff `x < y`, but not necessarily consecutive (i.e., there might be ids `1, 2, 3` and `5`, but not `4`). The comparision is done after having casted the ids to ints (so they need to be castable to ints).
* The `scheduled_aks` and `config` fields are optional.
* AKs set via the `scheduled_aks` field are not moved in time, their room may be changed if the corresponding setting is set.

#### Todos

#### JSON
```json
{
    "aks": [
        {
            "id": UNIQUE ID OF AN AK (int),
            "duration": NUMBER OF CONSECUTIVE SLOT UNITS (int),
            "properties": {
                "conflicts": [ "ID OF AN AK", "ID OF ANOTHER AK" ],
                "dependencies": [ "ID OF AN AK", "ID OF ANOTHER AK" ],
            },
            "room_constraints": [
                "constraint_label_1",
                "constraint_label_2"
            ],
            "time_constraints": [
                "constraint_label_1",
                "constraint_label_2"
            ],
            "info": {
                "name": "Name of an AK",
                "head": "Name of the head of the AK",
                "description": "Short description of the AK",
                "reso": IS THIS A RESO AK (bool)
            }
        }
    ],
    "rooms": [
        {
            "id": UNIQUE ID OF A ROOM (int),
            "info": {
                "name": "Name of the room"
            },
            "capacity": NUMBER OF POSSIBLE PARTICIPANTS (int),
            "fulfilled_room_constraints": [
                "constraint_label_1",
                "constraint_label_2"
            ],
            "time_constraints": [
                "constraint_label_1",
                "constraint_label_2"
            ]
        }
    ],
    "participants": [
        {    
            "id": UNIQUE ID OF A PARTICIPANT (int),
            "info": {
                "name": "Name of the Person"
            },
            "preferences": [
                {
                    "ak_id": "ID OF THE AK",
                    "required": IS THIS PARTIC. ESSENTIAL FOR THE AK (bool),
                    "preference_score": INCREASING PREF. SCORE (int)
                }
            ],
            "room_constraints": [
                "constraint_label_1",
                "constraint_label_2"
            ],
            "time_constraints": [
                "constraint_label_1",
                "constraint_label_2"
            ]
        }
    ],
    "timeslots": {
        "info": {
            "duration": "Duration of a slot unit",
        },
        "blocks": [
            [
                {
                    "id": UNIQUE (CHRONOLOGICAL) ID OF THE TIME SLOT (int),
                    "info": {
                        "start": "Start date & time"
                    },
                    "fulfilled_time_constraints": [
                        "constraint_label_1",
                        "constraint_label_2"
                    ]
                }
            ]
        ]
    },
    "scheduled_aks": [
        {
            "ak_id": UNIQUE ID OF THE ,
            "room_id": UNIQUE ID OF A ROOM,
            "timeslot_ids": [time_slot_id],
            "participant_ids": [participant_id],
        }
    ],
    "config": {
        "mu": VALUE OF MU,
        "allow_unscheduled_aks": Boolean,
        "allow_changing_rooms": Boolean,
        "max_num_timeslots_before_break": Integer
    },
    "info": {}
}
```

## Output (solver $\to$ frontend)

#### Assumptions
*

#### Notes
* TODO: error handling
* The `input` field can be used for looking up the info for an output view of the results
 

#### JSON
```json
{
    "scheduled_aks": [
        {
            "ak_id": UNIQUE ID OF THE ,
            "room_id": UNIQUE ID OF A ROOM,
            "timeslot_ids": [time_slot_id],
            "participant_ids": [participant_id],
        }
    ],
    "input": JSON INPUT FROM ABOVE
}
```