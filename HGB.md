```json
{
    "count": 1,
    "name": "generatedgun",
    "parameters": {
        "classMultiplier": 1.0,
        "description": "^blue;Wets ^white; your soil and plants ^green;grass seeds ^white;with ease!",
        "directories": [
            "/items/guns/randomgenerated/dungeon/flamethrower/"
        ],
        "drawables": [
            {
                "image": "/items/guns/randomgenerated/dungeon/flamethrower/butt/7.png?replace;E35F5D=00FF22;B22042=00D61D;871132=00A115",
                "position": [
                    -10.0,
                    0.0
                ]
            },
            {
                "image": "/items/guns/randomgenerated/dungeon/flamethrower/middle/1.png?replace;E35F5D=00FF22;B22042=00D61D;871132=00A115",
                "position": [
                    0.0,
                    0.0
                ]
            },
            {
                "image": "/items/guns/randomgenerated/dungeon/flamethrower/barrel/4.png?replace;E35F5D=00FF22;B22042=00D61D;871132=00A115",
                "position": [
                    11.0,
                    0.0
                ]
            }
        ],
        "firePosition": [
            20,
            3
        ],
        "fireSound": [
            "/sfx/gun/fireblast.wav"
        ],
        "fireTime": 0.05,
        "generated": true,
        "handPosition": [
            -3.5,
            0
        ],
        "hands": [
            2,
            2
        ],
        "inaccuracy": 0.25,
        "inventoryIcon": [
            {
                "image": "/items/guns/randomgenerated/dungeon/flamethrower/butt/7.png?replace;E35F5D=00FF22;B22042=00D61D;871132=00A115",
                "position": [
                    -10.0,
                    0.0
                ]
            },
            {
                "image": "/items/guns/randomgenerated/dungeon/flamethrower/middle/1.png?replace;E35F5D=00FF22;B22042=00D61D;871132=00A115",
                "position": [
                    0.0,
                    0.0
                ]
            },
            {
                "image": "/items/guns/randomgenerated/dungeon/flamethrower/barrel/4.png?replace;E35F5D=00FF22;B22042=00D61D;871132=00A115",
                "position": [
                    11.0,
                    0.0
                ]
            }
        ],
        "itemName": "generatedgun",
        "level": 1.0,
        "levelScale": 1.0,
        "maxStack": 1,
        "multiplier": 1.0,
        "muzzleEffect": {
            "animation": "/animations/muzzleflash/flamemuzzle/flamemuzzle.animation",
            "fireSound": [
                {
                    "file": "/sfx/gun/fireblast.wav"
                }
            ]
        },
        "muzzleFlashes": [
            "/animations/muzzleflash/flamemuzzle/flamemuzzle.animation"
        ],
        "name": "flamethrower",
        "projectile": {
            "actionOnReap": [
                {
                    "action": "projectile",
                    "angleAdjust": 0,
                    "fuzzAngle": 360,
                    "inheritDamageFactor": 0.2,
                    "type": "flowerygrassseeds"
                },
                {
                    "action": "projectile",
                    "angleAdjust": 0,
                    "fuzzAngle": 360,
                    "inheritDamageFactor": 0.2,
                    "type": "grassseeds"
                },
                {
                    "action": "projectile",
                    "angleAdjust": 0,
                    "fuzzAngle": 360,
                    "inheritDamageFactor": 0.2,
                    "type": "grassseeds"
                }
            ],
            "level": 1.0,
            "power": 0,
            "speed": 100,
            "timeToLive": 1
        },
        "projectileCount": 5,
        "projectileSeparation": 0.1,
        "projectileType": "watersprinkledroplet",
        "rarity": "Legendary",
        "recoilTime": 0.1,
        "shortdescription": "^blue;Hydro^white;-^Green;grass ^white;Blaster",
        "twoHanded": true,
        "weaponType": "^red;T^orange;e^yellow;r^green;r^blue;a^violet;f^red;o^orange;r^yellow;m^green;e^blue;r"
    }
}
```