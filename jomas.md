app.py
import streamlit as st
import urllib.parse

# add icon here
st.set_page_config(
    page_title="DermaScan",  
    page_icon="🩺",  
    layout="centered" 
)

st.title("DermaScan")

st.title("Skin Disease Treatment Locator")

st.write("### Enter Location")
user_location = st.text_input("Enter your city (and state if needed)")

if user_location:
    formatted_location = urllib.parse.quote_plus(user_location.strip())
    try:
        with open("api_key.txt", "r") as file:
            api_key = file.readline().strip() 
    except Exception as e:
        st.error(f"Error reading API key: {e}")
        api_key = None

    if api_key:
        google_maps_url = f"https://www.google.com/maps/embed/v1/search?key={api_key}&q=dermatology+clinics+near+{formatted_location}"

        st.write("### Map Showing Treatment Centers Nearby")
        st.components.v1.html(
            f'<iframe width="600" height="450" style="border:0" loading="lazy" allowfullscreen '
            f'src="{google_maps_url}"></iframe>',
            height=450,
        )

        ##hi
    else:
        st.error("API Key is missing or incorrect.")


















google_drive_dataset.py
# We are utilizing Google Drive as a Cloud Storage Space to keep all the files in the dataset 'ham10000'
# We are using this method to keep data because GitHub wouldn't let us upload 5gb worth of content in a single repo :(
# Put the ham10000 folder inside a preceding directory from DermaScan folder (i.e. the folder before DermaScan)

import gdown  # Install via pip install gdown

# Google Drive file ID (Get from the shareable link)
file_id = "your_file_id_here"
destination = "data/dataset.zip"

# Download dataset (should download as a zip file)
gdown.download("https://drive.google.com/drive/folders/1vL3aKd1rUymI9HNBoJRaiaT5x8FRoCOt?usp=sharing", destination, quiet=False)


















requirements.txt
streamlit
pandas
tensorflow
numpy
matplotlib
scikit-learn
opencv-python
seaborn
gdown
os
kagglehub
kaggle
transformations


















pages/About.py
import streamlit as st

st.set_page_config(
    page_title="About DermaScan",
    page_icon="🩺",
    layout="centered"
)


st.markdown(
    """
    <style>
        body {
            margin: 0;
            padding: 0;
        }
    
        .video-container {
            width: 100%;
            height: 100vh;
            overflow: hidden;
            z-index: -1;  
        }

        video {
            width: 100%;
            height: 100%;
            object-fit: cover;  
        }

        
        .overlay {
            position: absolute; 
            top: 30%;  
            left: 50%;
            transform: translateX(-50%);
            background: rgba(255, 255, 255, 0.8);
            padding: 40px;
            border-radius: 10px;
            text-align: center;
            font-size: 40px;
            font-weight: bold;
            color: #333;
            z-index: 1;
            width: 80%;
            max-width: 1200px;
        }

        
        .content-container {
            position: relative;
            z-index: 3;
            padding: 20px;
        }

    </style>

    <div class="video-container">
        <video autoplay loop muted>
            <source src="https://www.pexels.com/download/video/3191861/" type="video/mp4">
        </video>
    </div>

    <!-- Title Overlay centered above the video -->
    <div class="overlay">DermaScan</div>

    <!-- Content area that will scroll -->
    <div class="content-container">
        <div class="content">
    """,
    unsafe_allow_html=True
)




st.title("About Us")
st.write("""
DermaScan is an interactive tool that allows users to input images of their skin and using a deep learning algorithm we here at DeepSeek will
         help identify any potential skin diseases or conditions you may possibly have from here users can simply enter in their location
         and we will show you the specialists for your condition in the area!

### Features:
- Identify Potential Skin Conditions/Diseases
- Find nearby dermatology clinics
- Interactive map
- Simple and fast location search
""")

st.markdown("</div>", unsafe_allow_html=True)


















pages/General Advice.py
import streamlit as st

st.title("🌿 Personalized Skincare Tips")

st.write("""
💡 **Understanding your skin type** is the first step to creating a great skincare routine.  
Select your skin type below to receive **personalized skincare recommendations**,  
including a **daily routine**, **recommended ingredients**, and **common mistakes to avoid**.
""")

# User selects skin type
skin_type = st.selectbox("🔍 Select your skin type:", ["-- Select --", "Dry", "Oily", "Combination", "Sensitive"])

if skin_type != "-- Select --":
    st.write(f"## ✨ Skincare Guide for {skin_type} Skin")
    
    # Recommended skincare routine
    st.subheader("📌 Daily Skincare Routine")

    if skin_type == "Dry":
        st.write("""
        **Morning Routine:**
        1️⃣ Use a gentle, hydrating cleanser (cream or oil-based).  
        2️⃣ Apply a hydrating toner (rose water or glycerin-based).  
        3️⃣ Use a **hyaluronic acid serum** to lock in moisture.  
        4️⃣ Apply a **rich moisturizer** with ceramides & shea butter.  
        5️⃣ Finish with a broad-spectrum **SPF 30+ sunscreen**.  

        **Night Routine:**
        1️⃣ Double cleanse if wearing makeup (oil-based first, then a gentle cleanser).  
        2️⃣ Use a **hydrating essence or toner** to prep the skin.  
        3️⃣ Apply a **moisturizing serum** (hyaluronic acid or niacinamide).  
        4️⃣ Lock in hydration with a **thick night cream** or sleeping mask.  
        """)

    elif skin_type == "Oily":
        st.write("""
        **Morning Routine:**
        1️⃣ Wash with a **foaming or gel-based cleanser**.  
        2️⃣ Apply an **alcohol-free toner** (witch hazel or green tea-based).  
        3️⃣ Use a **niacinamide or salicylic acid serum** to reduce oil.  
        4️⃣ Apply a lightweight, oil-free **gel moisturizer**.  
        5️⃣ Finish with a **matte SPF 30+ sunscreen**.  

        **Night Routine:**
        1️⃣ Cleanse with a **salicylic acid-based cleanser**.  
        2️⃣ Use a gentle exfoliant (2-3 times per week, **avoid over-exfoliating**).  
        3️⃣ Apply a **lightweight serum** (retinol or tea tree oil for acne).  
        4️⃣ Finish with an **oil-free moisturizer**.  
        """)

    elif skin_type == "Combination":
        st.write("""
        **Morning Routine:**
        1️⃣ Use a **gentle foaming cleanser** (not too drying).  
        2️⃣ Apply a **hydrating toner** (rose water or aloe vera-based).  
        3️⃣ Use a serum targeting **oily zones** (niacinamide) & **dry zones** (hyaluronic acid).  
        4️⃣ Apply a **lightweight, non-greasy moisturizer**.  
        5️⃣ Finish with a **broad-spectrum SPF 30+ sunscreen**.  

        **Night Routine:**
        1️⃣ Double cleanse if wearing makeup.  
        2️⃣ Use a **gentle exfoliant (once or twice a week)**.  
        3️⃣ Apply a **targeted treatment** (retinol for fine lines, salicylic acid for oil control).  
        4️⃣ Lock in hydration with a **lightweight night cream**.  
        """)

    elif skin_type == "Sensitive":
        st.write("""
        **Morning Routine:**
        1️⃣ Wash with a **fragrance-free, hypoallergenic cleanser**.  
        2️⃣ Apply a **soothing toner** (chamomile or oat-based).  
        3️⃣ Use a **barrier-repair serum** (ceramides, squalane, or centella asiatica).  
        4️⃣ Apply a **gentle moisturizer** (no alcohol, parabens, or artificial fragrance).  
        5️⃣ Use a **mineral sunscreen** (zinc oxide-based, SPF 30+).  

        **Night Routine:**
        1️⃣ Cleanse with a **mild, non-foaming cleanser**.  
        2️⃣ Use a **hydrating mist or calming essence**.  
        3️⃣ Apply a **gentle serum** (avoid retinol unless recommended by a doctor).  
        4️⃣ Finish with a **fragrance-free, soothing moisturizer**.  
        """)

    # Recommended ingredients
    st.subheader("🌱 Best Ingredients for Your Skin Type")
    
    if skin_type == "Dry":
        st.write("""
        ✅ **Hydration Boosters:** Hyaluronic acid, glycerin, ceramides, squalane.  
        ✅ **Nourishing Oils:** Jojoba oil, argan oil, shea butter.  
        ✅ **Calming Agents:** Aloe vera, oat extract.  
        """)
    elif skin_type == "Oily":
        st.write("""
        ✅ **Oil Control:** Niacinamide, salicylic acid, witch hazel.  
        ✅ **Pore Refiners:** Clay (kaolin, bentonite), zinc PCA.  
        ✅ **Antibacterial:** Tea tree oil, green tea extract.  
        """)
    elif skin_type == "Combination":
        st.write("""
        ✅ **Hydration for Dry Areas:** Hyaluronic acid, ceramides.  
        ✅ **Oil Control for T-Zone:** Niacinamide, green tea extract.  
        ✅ **Balanced Exfoliation:** Lactic acid, polyhydroxy acids (PHAs).  
        """)
    elif skin_type == "Sensitive":
        st.write("""
        ✅ **Barrier Repair:** Ceramides, squalane, centella asiatica.  
        ✅ **Soothing Ingredients:** Oat extract, chamomile, licorice root.  
        ✅ **Minimalist Approach:** Avoid alcohol, fragrances, sulfates.  
        """)

    # Common mistakes to avoid
    st.subheader("🚫 Common Skincare Mistakes to Avoid")

    
    if skin_type == "Dry":
        st.markdown("""
            ❌ Using foaming cleansers that strip moisture.<br>
            ❌ Skipping moisturizer.<br>
            ❌ Taking hot showers that dehydrate skin.<br>
        """, unsafe_allow_html=True)
    
    elif skin_type == "Oily":
        st.markdown("""
            ❌ Overwashing, which triggers more oil production.<br>
            ❌ Using alcohol-based toners that cause irritation.<br>
            ❌ Avoiding moisturizer (even oily skin needs hydration!).<br>
        """, unsafe_allow_html=True)
    elif skin_type == "Combination":
        st.markdown("""
            ❌ Using the same routine for entire face.<br>
            ❌ Ignoring different needs of T-zone and dry areas.<br>
            ❌ Over-exfoliating, which worsens oil and dryness.<br>
        """, unsafe_allow_html=True)
    elif skin_type == "Sensitive":
        st.markdown("""
            ❌ Using too many active ingredients at once.<br>
            ❌ Trying harsh exfoliants (like strong retinol or glycolic acid).<br>
            ❌ Ignoring patch tests before trying new products.<br>
        """, unsafe_allow_html=True)

    # Final advice
    st.subheader("📌 Final Tips")
    st.write("""
    ✅ Always wear **sunscreen daily** to protect your skin.  
    ✅ Keep a **simple, consistent routine**—avoid too many new products.  
    ✅ Drink **plenty of water** and follow a **healthy diet** for clear skin.  
    """)




    st.markdown("## 📚 Sources")

    if skin_type == "Dry":
        with st.expander("🔹 Sources for Dry Skin"):
            st.markdown("""
            🔗 [American Academy of Dermatology - Dry Skin Care](https://www.aad.org/public/everyday-care/skin-care-basics/dry/relieve-dry-skin)  
            🔗 [Cleveland Clinic - Managing Dry Skin](https://my.clevelandclinic.org/health/diseases/17833-dry-skin)  
            """)

    elif skin_type == "Oily":
        with st.expander("🔹 Sources for Oily Skin"):
            st.markdown("""
            🔗 [Harvard Health - Oily Skin](https://www.health.harvard.edu/blog/skin-care-tips-for-people-with-oily-skin-2019041816462)  
            🔗 [National Library of Medicine - Oily Skin & Acne](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5605216/)  
            """)

    elif skin_type == "Combination":
        with st.expander("🔹 Sources for Combination Skin"):
            st.markdown("""
            🔗 [Johns Hopkins Medicine - Combination Skin](https://www.hopkinsmedicine.org/health/wellness-and-prevention/skin-care-tips-for-every-type-of-skin)  
            🔗 [Mayo Clinic - Understanding Skin Type](https://www.mayoclinic.org/healthy-lifestyle/adult-health/in-depth/skin-care/art-20048237)  
            """)

    elif skin_type == "Sensitive":
        with st.expander("🔹 Sources for Sensitive Skin"):
            st.markdown("""
            🔗 [American Academy of Dermatology - Sensitive Skin](https://www.aad.org/public/everyday-care/skin-care-basics/sensitive)  
            🔗 [Healthline - Ingredients to Avoid](https://www.healthline.com/health/beauty-skin-care/sensitive-skin-care)  
            """)

    with st.expander("🌍 General Skincare Advice"):
        st.markdown("""
        🔗 [AAD - Skincare Tips](https://www.aad.org/public/everyday-care/skin-care-basics)  
        🔗 [NIH - Science of Skincare](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5796020/)  
        """)

st.success("✨ Healthy skin starts with the right routine! Stay consistent and listen to your skin’s needs. 😊")


















pages/Image.py
import streamlit as st
from PIL import Image
import numpy as np
import os

# Load your pre-trained deep learning model
# model = tf.keras.models.load_model("your_model_path")

def predict_image(image):
    # Preprocess the image before passing it into the model
    img = image.resize((224, 224))  # Resize to your model's expected input size
    img = np.array(img) / 255.0  # Normalize if necessary
    img = np.expand_dims(img, axis=0)  # Add batch dimension
    
    # Use the model to predict
    # prediction = model.predict(img)
    
    # For demonstration purposes, let's assume the model predicts a "skin condition"
    prediction = "Possible dermatological condition: Acne"  # This should be your model's output
    
    return prediction

def save_image(uploaded_file):
    upload_path = "uploaded_images"
    if not os.path.exists(upload_path):
        os.makedirs(upload_path)
    
    file_path = os.path.join(upload_path, uploaded_file.name)
    with open(file_path, "wb") as f:
        f.write(uploaded_file.getbuffer())
    return file_path

def main():
    st.title("DermaScan: Dermatological Condition Detection")
    
    st.write("Upload your image and let the AI analyze it to detect potential skin conditions!")
    
    uploaded_file = st.file_uploader("Choose an image...", type=["jpg", "jpeg", "png"])
    
    if uploaded_file is not None:
        image = Image.open(uploaded_file)
        st.image(image, caption="Uploaded Image", use_container_width=True)
        
        saved_image_path = save_image(uploaded_file)
        st.write(f"Image saved at: {saved_image_path}")
        
        prediction = predict_image(image)
        
        st.write(f"Prediction: {prediction}")
    
if __name__ == "__main__":
    main()


















pages/Know Your Condition?.py
import streamlit as st
import urllib.parse

st.title("Already Know Your Condition? Find a Dermatologist!")

st.write("### Enter Disease or Condition")
condition = st.text_input("Enter a skin condition (e.g., Acne, Eczema, Psoriasis)")

st.write("### Enter Your Location")
user_location = st.text_input("Enter your city (and state if needed)")

if st.button("Find Specialists"):
    if condition and user_location:
        formatted_condition = urllib.parse.quote_plus(condition.strip())
        formatted_location = urllib.parse.quote_plus(user_location.strip())

        try:
            with open("api_key.txt", "r") as file:
                api_key = file.readline().strip()
        except Exception as e:
            st.error(f"Error reading API key: {e}")
            api_key = None

        if api_key:
            google_maps_url = f"https://www.google.com/maps/embed/v1/search?key={api_key}&q={formatted_condition}+specialist+near+{formatted_location}"

            st.write("### Specialists Near You")
            st.components.v1.html(
                f'<iframe width="600" height="450" style="border:0" loading="lazy" allowfullscreen '
                f'src="{google_maps_url}"></iframe>',
                height=450,
            )
        else:
            st.error("API Key is missing or incorrect.")
    else:
        st.warning("Please enter both a condition and a location.")

















skin_cancer_cnn.py
import numpy             as np
import pandas            as pd
import tensorflow        as tf
import matplotlib.pyplot as plt
import seaborn           as sns
import os

from keras._tf_keras.keras.preprocessing.image import ImageDataGenerator
from keras._tf_keras.keras.preprocessing.image import ImageDataGenerator
from keras._tf_keras.keras.models              import Sequential
from keras._tf_keras.keras.layers              import Conv2D, MaxPooling2D, Flatten, Dense, Dropout, BatchNormalization
from keras._tf_keras.keras.optimizers          import Adam
from keras._tf_keras.keras.callbacks import ModelCheckpoint   



os.system('cls' if os.name == 'nt' else 'clear')
epoch_val = int(input("Enter epoch value: "))





# make sure you're in DermaScan directory when executing this
data_dir = "../../ham10000/HAM10000_images/"
metadata = pd.read_csv("../../ham10000/HAM10000_metadata.csv")
metadata['image_id'] = metadata['image_id'] + '.jpg'
#print(metadata.head())
#print(os.path.exists(data_dir))

# define image parameters
IMG_SIZE = 128  # Resize images to 128x128
BATCH_SIZE = 32

data_gen = ImageDataGenerator(
    rescale=1./255,
    validation_split=0.2,
    horizontal_flip=True,
    rotation_range=15
)

train_data = data_gen.flow_from_dataframe(
    dataframe=metadata,
    directory=data_dir,
    x_col="image_id",
    y_col="dx",
    target_size=(IMG_SIZE, IMG_SIZE),
    batch_size=BATCH_SIZE,
    class_mode='categorical',
    subset='training'
)

val_data = data_gen.flow_from_dataframe(
    dataframe=metadata,
    directory=data_dir,
    x_col="image_id",
    y_col="dx",
    target_size=(IMG_SIZE, IMG_SIZE),
    batch_size=BATCH_SIZE,
    class_mode='categorical',
    subset='validation'
    
)











# Define CNN model
model = Sequential([
    Conv2D(32, (3, 3), activation='relu', input_shape=(IMG_SIZE, IMG_SIZE, 3)),
    MaxPooling2D(2, 2),
    BatchNormalization(),
    
    Conv2D(64, (3, 3), activation='relu'),
    MaxPooling2D(2, 2),
    BatchNormalization(),
    
    Conv2D(128, (3, 3), activation='relu'),
    MaxPooling2D(2, 2),
    BatchNormalization(),
    
    Flatten(),
    Dense(256, activation='relu'),
    Dropout(0.5),
    Dense(len(train_data.class_indices), activation='softmax')
])

# Compile the model
model.compile(optimizer=Adam(learning_rate=0.0001),
              loss='categorical_crossentropy',
              metrics=['accuracy'])



checkpoint = ModelCheckpoint(
    'model_checkpoint.h5', 
    monitor='val_loss', 
    save_best_only=True, 
    verbose=1
)


# Train the model
history = model.fit(
    train_data,
    validation_data=val_data,
    epochs=epoch_val
)

# Evaluate model
acc = history.history['accuracy']
val_acc = history.history['val_accuracy']
loss = history.history['loss']
val_loss = history.history['val_loss']

epochs_range = range(epoch_val)
plt.figure(figsize=(12, 4))
plt.subplot(1, 2, 1)
plt.plot(epochs_range, acc, label='Training Accuracy')
plt.plot(epochs_range, val_acc, label='Validation Accuracy')
plt.legend(loc='lower right')
plt.title('Training and Validation Accuracy')

plt.subplot(1, 2, 2)
plt.plot(epochs_range, loss, label='Training Loss')
plt.plot(epochs_range, val_loss, label='Validation Loss')
plt.legend(loc='upper right')
plt.title('Training and Validation Loss')
plt.show()


#tf.keras._tf_keras.keras.backend.clear_session()
del train_data
del val_data
del model
import gc
gc.collect()