# Purpose
A state-machine controller that can be scripted to easily create new creeps.
# Concept
The controller defines the behaviour via **states**. Starting from a Start State. 
From any state the controller can move on to another state if one or multiple **condition** is satisfied.
Being in one state the controller chooses one or multiple **action** that will be the current behaviour of the Actor.
# Json template
The whole json template would look like this:

    [{"name":"scripted_controller","set":[{
    "states":[{
        "identifier":"user_defined_state_name_1",
        "start":1,
        "nodes":[{
            "conditions":
                [{ "name":"programmed_cond_1","param1":"param","param2":"param"},
                 { "name":"programmed_cond_2","param1":"param","param2":"param"}],
            "state_id":"user_defined_destination_state_name_1"
        },
        {
            "conditions":
                [{ "name":"programmed_cond_3","param1":"param","param2":"param"},
                 { "name":"programmed_cond_4","param1":"param","param2":"param"}],
            "state_id":"user_defined_destination_state_name_2"
        }],
        "actions":[{
                [
                    { "name":"programmed_action_1","duration":2.0,"duration_variance":1.0,"weight":3,
                        "params":{"param1","param"...}},
                    { "name":"programmed_action_2","weight":1 }
                ],
                [
                    { "name":"programmed_action_3","weight":1 },
                    { "name":"programmed_action_4","weight":1 }
                ]
        }]
    },{
    "identifier":user_defined_state_name_2",...
    ]
    }]}]

Where:

     "states":[{
Defines the separate states
## One state has
    "identifier":"user_defined_state_name_1",
A user defined unique id in the scripted controller scope for the state.

        "start":1,
Means this is the start state

        "nodes":[{
Defines the possible jumps to other states

        "actions":[{
The actions that can be picked for the actor. Actions in one array element are exclusive - one will be picked at a time. action_1 or action_2 will be picked. One or the other. AND one will be picked from action_3 or action_4 the same time.
## One node has
            "conditions":
These defines the conditions that has to satisfy to jump into an other state. Using AND between these conditions.

            "state_id":"user_defined_destination_state_name_1"
An Identifier where the controller jumps if all conditions are satisfied.
### One condition has
               [{ "name":"programmed_cond_1","param1":"param","param2":"param"},
A programmed name like "is_hit" or "chance" or "distance_to_target" and several parameters like "probablity":30.
## One action has
                   { "name":"programmed_action_1","duration":2.0,"duration_variance":1.0,"weight":3,
A programmed name like "bite" or "move_towards_target" or "freelance" or "shoot_target". A duration(?) how long this can take. A weight, the possibility to pick this action.

                        "params":{"param1","param"...}},
The picked actions parameters. Like "damage":10, "frequency":0.5 or duration will be moved to this place.

# Sample
A sample scripted ai could look like this:

    [{"name":"scripted_controller","set":[{
    "states":[{
        "identifier":"chillin",
        "start":1,
        "nodes":[{
            "conditions":
                [{ "name":"is_hit"},
                 { "name":"distance_to_aggressor","less":2500 }],
            "state_id":"aggro"
        },
        {
            "conditions":
                [{ "name":"distance_to_aggressor","less":1000 },
                 { "name":"line_of_sight","class":"player" }],
            "state_id":"aggro"
        },
        {
            "conditions":
                [{ "name":"health","percent":20 }],
            "state_id":"steamed"
        }],
        "actions":[{
                [
                    { "name":"freelance","duration":4.0,"duration_variance":1.0,"weight":3},
                    { "name":"stay","duration":6.0,"duration_variance":2.0,"weight":1 }
                ],
                [
                    { "name":"sing","weight":1,"params":{"song_name":"nice_song"} },
                    { "name":"silent","duration":10.0,"duration_variance":1.0,"weight":10 }
                ]
        }]
    },{
    "identifier":"aggro",
        "start":1,
        "nodes":[{
            "conditions":
                [{ "name":"is_not_hit","for":10.0 },
                { "name":"distance_to_aggressor","greater":2500 }],
            "state_id":"chillin"
        },
        {
            "conditions":
                [{ "name":"health","percent":20 }],
            "state_id":"steamed"
        }],
        "actions":[{
                [
                    { "name":"shoot_like_crazy","duration":4.0,"duration_variance":1.0,"weight":10},
                    { "name":"shoot_the_mega_death","duration":6.0,"duration_variance":2.0,"weight":1 }
                ],
                [
                    { "name":"move_towards","duration":4.0,"duration_variance":1.0,"weight":2 },
                    { "name":"strafe","duration":3.0,"duration_variance":1.0,"weight":1 }
                ],
                [
                    { "name":"select_target", "weight":1,"params":{"order_of_selection":{"current","last_hit_by","closest"}} }
                ]
        }]
    }]
    }]}]
 