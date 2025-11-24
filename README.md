# Nutella reklama prompt generator (Python)
scenes = [
    {
        "duration": 10,
        "prompt": "Close-up of a glass jar of Nutella inside a refrigerator, condensation droplets on the cold glass. A hand reaches in, fingers gripping the lid firmly. Slow, satisfying twist opens the jar with a soft *pop* sound effect implied visually. The rich, glossy chocolate-hazelnut spread glistens under the fridge light. Camera slowly pushes in as the lid comes off. Ultra realistic, cinematic lighting, high detail, 8K resolution, physically accurate physics, smooth camera movements, shallow depth of field."
    },
    {
        "duration": 10,
        "prompt": "Extreme close-up of a perfectly golden-brown slice of toasted bread on a rustic wooden cutting board. A knife with a wooden handle dips into the open Nutella jar, scooping up a thick, velvety swirl of spread. The knife glides smoothly across the toast surface, leaving behind a luscious, glossy trail of Nutella that stretches slightly and settles naturally. Crumbs fall gently. Warm, inviting morning sunlight streams from the side, highlighting the texture. Ultra realistic, cinematic lighting, high detail, 8K resolution, physically accurate physics (viscosity, adhesion), smooth camera movement, shallow depth of field."
    },
    {
        "duration": 10,
        "prompt": "Dynamic slow-motion shot: Whole, roasted hazelnuts and cracked halves tumble onto a clean white marble surface next to the Nutella jar. Some nuts bounce realistically, others roll to a stop. One nut rolls directly towards the camera, stopping just at the edge of frame. The focus shifts subtly between the nuts and the jar label showing 'FERRERO'. Background is softly blurred. Warm, natural light. Ultra realistic, cinematic lighting, high detail, 8K resolution, physically accurate physics (collision, bounce, friction), smooth camera movement, shallow depth of field."
    },
    {
        "duration": 10,
        "prompt": "Medium shot: A steaming cup of black tea sits beside the Nutella-covered toast on a cozy kitchen table near a window. Sunlight catches the steam rising from the cup and the glossy Nutella. A hand picks up the toast, taking a bite. The camera focuses on the bite mark, showing the perfect texture contrast between crispy toast and creamy Nutella. The background shows a soft-focus view of a sunny garden. Ultra realistic, cinematic lighting, high detail, 8K resolution, physically accurate physics (steam, texture), smooth camera movement, shallow depth of field."
    },
    {
        "duration": 10,
        "prompt": "Slow pan around the open Nutella jar sitting on a sunlit windowsill. Dust motes float in the golden rays of afternoon sun. The light reflects beautifully off the smooth, dark surface of the spread. The camera tilts up slightly to show the iconic red 'Nutella' logo on the label, crisp and clear. Gentle, warm ambiance. Ultra realistic, cinematic lighting, high detail, 8K resolution, physically accurate physics (light refraction, dust particles), smooth camera movement, shallow depth of field."
    },
    {
        "duration": 10,
        "prompt": "Final shot: The full Nutella jar, perfectly centered, against a clean, minimalist white background. The camera slowly zooms in on the label, focusing sharply on the 'Nutella' logo and the 'FERRERO' text below it. Subtle lens flare adds polish. Text appears elegantly on screen: 'The Irresistible Taste of Hazelnut & Chocolate' followed by 'Find Your Joy'. Smooth, polished finish. Ultra realistic, cinematic lighting, high detail, 8K resolution, physically accurate physics (glass reflection, label texture), smooth camera movement, shallow depth of field."
    }
]

# Output prompts to console or file
for i, scene in enumerate(scenes):
    print(f"Сцена {i+1} ({scene['duration']} сек):")
    print(scene['prompt'])
    print("-" * 80)
