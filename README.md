# Harvad-Project
import streamlit as st
import requests
import mysql.connector

#------------------------------------
#Stramlite applay out
#------------------------------------
st.set_page_config(page_title="Harvard Art Museums Explorer",layout="wide")
st.title("Harvard Art Museums Data Explorer")

#Fecth classifications


api_key = "8c8d4a19-89ca-40de-9c81-917efcc76539"
classification_url = "https://api.harvardartmuseums.org/classification"

params = { "apikey": api_key,
          "size":100}

response = requests.get(classification_url,params)
data = response.json()
records = data.get("records")


# Get any 5 classifications for thatobject count should be more than or equal to 2500

classifications = []
for record in records:
    if record["objectcount"]>=2500:
        classifications.append(record["name"])
classifications5 = classifications[1:6]


selected_classfication = st.multiselect("Select the classification",classifications5)

#-------------------------------------------------------------------------------------------------------------------------
#Collect Data
#-------------------------------------------------------------------------------------------------------------------------

if st.button("collect data"):
    if not selected_classfication:
        st.warning("Please select atleast one classifications:")
    else:
        st.info(f"Fetching records for classification: {selected_classfication}")
        api_key = "8c8d4a19-89ca-40de-9c81-917efcc76539"
        object_url = "https://api.harvardartmuseums.org/object"

        final_records = []
        for classification in selected_classfication:
            classfication_records = []
            for page in range(1,26):
                params = {"apikey":api_key,
                        "size":100,
                        "page":page,
                        "classification":classification}

                response = requests.get(object_url,params)
                data=response.json()
                records = data["records"]
                for record in records:
                    classfication_records.append(record)
                    if len(classfication_records)>2500:
                        print("It exisits 2500 records")
                        break
                    if not data["info"].get('next'):
                        print("it bek before")
                        break
            final_records.extend(classfication_records)
            
            st.success(f"✅ Collected {len(classfication_records)} records for {classification}")

        st.success(f"🎉 Total collected: {len(final_records)} records across {len(selected_classfication)} classifications")

#-----------------------------------------------------------------------------------------------------------------------------------------------------
# preparing for SQL
#--------------------------------------------------------------------------------------------------------------------------------------------------------
    artifact_metadata = []
    artifact_media = []
    artifact_colors = []

    for record in final_records:
        metadata = {"id": record.get("id"),
                        "title": record.get("title"),
                        "culture": record.get("culture"),
                        "period": record.get("period"),
                        "century": record.get("century"),
                        "medium": record.get("medium"),
                        "dimensions": record.get("dimensions"),
                        "description": record.get("description"),
                        "department": record.get("department"),
                        "classification": record.get("classification"),
                        "accessionyear": record.get("accessionyear"),
                        "accessionmethod": record.get("accessionmethod")}
        artifact_metadata.append(metadata)

        media = {"objectid": record.get("objectid"),
                    "imagecount": record.get("imagecount"),
                    "mediacount": record.get("mediacount"),
                    "colorcount": record.get("colorcount"),
                    "rank": record.get("rank"),
                    "datebegin": record.get("datebegin"),
                    "dateend": record.get("dateend")}
        artifact_media.append(media)

        for colors in record.get("colors", []):
                color_data = {"objectid": record["objectid"],
                            "color": colors["color"],
                            "spectrum": colors["spectrum"],
                            "hue": colors["hue"],
                            "percent": colors["percent"],
                            "css3": colors["css3"]}
                artifact_colors.append(color_data)

    st.session_state["artifact_metadata"] = artifact_metadata
    st.session_state["artifact_media"] = artifact_media
    st.session_state["artifact_colors"] = artifact_colors

# ------------------------
# Show Data
# ------------------------

if st.button("Show Data"):
    if all(key in st.session_state for key in ["artifact_metadata", "artifact_media", "artifact_colors"]):
        
        # Dropdown to select which table to display
        table_choice = st.selectbox("Select a table to display:",["artifact_metadata", "artifact_media", "artifact_colors"])

        # Display the selected table (first 10 rows)
        if table_choice == "artifact_metadata":
            st.write(st.session_state["artifact_metadata"][:10])
        elif table_choice == "artifact_media":
            st.write(st.session_state["artifact_media"][:10])
        elif table_choice == "artifact_colors":
            st.write(st.session_state["artifact_colors"][:10])

    else:
        st.warning("⚠️ Please collect data first!")

# ------------------------
# 💾 Insert into SQL
# ------------------------
if st.button("Insert into SQL"):
    if ("artifact_metadata" in st.session_state and "artifact_media" in st.session_state and "artifact_colors" in st.session_state):
        conn = mysql.connector.connect(host="localhost", user="root", password="S23a1995!", database="harvards")
        cursor = conn.cursor()

        cursor.execute("""create table if not exists artifact_metadata(
                            id int primary key,
                            title text,
                            culture text,
                            period text,
                            century text,
                            medium text,
                            dimensions text,
                            description text,
                            department text,
                            classification text,
                            accessionyear int,
                            accessionmethod text)""")

        cursor.execute("""create table if not exists artifact_media(
                            objectid int PRIMARY KEY,
                            imagecount int,
                            mediacount integer,
                            colorcount integer,
                            `rank` INT,
                            datebegin integer,
                            dateend integer,
                            FOREIGN key (objectid) references artifact_metadata(id))""")

        cursor.execute("""CREATE TABLE IF NOT exists artifact_colors(
                            objectid int,
                            color varchar(255),
                            spectrum text,
                            hue text,
                            percent real,
                            css3 text,
                            primary key (objectid, color),
                            Foreign key(objectid) references artifact_metadata(id))""")

        metadata_mysql = ("""insert into artifact_metadata(id, title,culture,period,century,medium,dimensions,description,department,classification,accessionyear,accessionmethod) values
                        (%(id)s,%(title)s,%(culture)s,%(period)s,%(century)s,%(medium)s,%(dimensions)s,%(description)s,%(department)s,%(classification)s,%(accessionyear)s,%(accessionmethod)s)ON DUPLICATE KEY UPDATE
                        title = VALUES(title),
                        culture = VALUES(culture),
                        period = VALUES(period),
                        century = VALUES(century),
                        medium = VALUES(medium),
                        dimensions = VALUES(dimensions),
                        description = VALUES(description),
                        department = VALUES(department),
                        classification = VALUES(classification),
                        accessionyear = VALUES(accessionyear),
                        accessionmethod = VALUES(accessionmethod)""")

        cursor.executemany(metadata_mysql, st.session_state["artifact_metadata"])
        conn.commit()

        media_mysql = ("""insert into artifact_media(objectid, imagecount,mediacount,colorcount,`rank`,datebegin,dateend) values
                                (%(objectid)s,%(imagecount)s,%(mediacount)s,%(colorcount)s,%(rank)s,%(datebegin)s,%(dateend)s) on duplicate key update
                                    imagecount = values(imagecount),mediacount = VALUES(mediacount),colorcount = VALUES(colorcount),`rank` = VALUES(`rank`),datebegin = VALUES(datebegin),
                                    dateend = VALUES(dateend)""")

        cursor.executemany(media_mysql, st.session_state["artifact_media"])
        conn.commit()

        colors_mysql = ("""insert into artifact_colors(objectid, color,spectrum,hue,percent,css3) values
                                (%(objectid)s,%(color)s,%(spectrum)s,%(hue)s,%(percent)s,%(css3)s)ON DUPLICATE KEY UPDATE
                                    spectrum = VALUES(spectrum),
                                    hue = VALUES(hue),
                                    percent = VALUES(percent),
                                    css3 = VALUES(css3)""")

        cursor.executemany(colors_mysql, st.session_state["artifact_colors"])
        conn.commit()

        cursor.close()
        conn.close()

        st.success("✅ Data inserted into MySQL successfully!")
    else:
        st.warning("No data available. Please collect first!")
    
query_options = {
    "select title,century from artifact_metadata": "select title,culture,century from artifact_metadata where culture = 'Flemish' and century = '16th century'",
    "What are the unique cultures represented in the artifacts?":"select distinct culture from artifact_metadata",
    "List all artifacts from the Archaic Period.":"select title from artifact_metadata where period like  '%Archaic Period%'",
    "List artifact titles ordered by accession year in descending order.":"select title,accessionyear from artifact_metadata order by accessionyear desc",
    "How many artifacts are there per department?":"select department, count(title) as Articate_count from artifact_metadata group by department",
    "Which artifacts have more than 3 images?":"select m.title, me.imagecount from artifact_metadata m inner join artifact_media me on m.id= me.objectid where imagecount>3 order by imagecount",
    "What is the average rank of all artifacts?":"select m.title, avg(me.rank) as average_rank from artifact_metadata m inner join artifact_media me on m.id= me.objectid group by m.title",
    "List all artifacts created between 1500 and 1600":"select * from artifact_metadata where century between '15th century' and '16th century'",
    "How many artifacts have no media files":"select * from artifact_metadata m left join artifact_media me on m.id= me.objectid where me.objectid is null",
    "What are all the distinct hues used in the dataset?":"select distinct hue from artifact_colors",
    "What are the top 5 most used colors by frequency?":"SELECT hue, COUNT(color) AS count FROM artifact_colors GROUP BY  hue ORDER BY count DESC LIMIT 5",
    "What is the average coverage percentage for each hue?":"SELECT hue, round(avg(percent)*100,2) AS Average_percent FROM artifact_colors GROUP BY  hue",
    "List all colors used for a given artifact ID.":"select distinct color from artifact_colors",
    "hat is the total number of color entries in the dataset?":"select count(color) as count from artifact_colors",
    "List artifact titles and hues for all artifacts belonging to the Byzantine culture.":"select m.title, c.hue from artifact_metadata m join artifact_colors c on m.id = c.objectid where m.culture like '%Byzantine%'",
    "List each artifact title with its associated hues.":"select m.title, c.hue from artifact_metadata m join artifact_colors c on m.id = c.objectid",
    "Get artifact titles, cultures, and media ranks where the period is not null.":"select m.title,m.culture,me.rank from artifact_metadata m left join artifact_media me on m.id= me.objectid where m.period is null",
    "Find artifact titles ranked in the top 10 that include the color hue grey":"select distinct m.title, me.rank,c.hue from artifact_metadata m join artifact_media me on m.id = me.objectid join artifact_colors c on m.id = c.objectid where  hue = 'Grey' order by me.rank limit 10",
    "How many artifacts exist per classification, and what is the average media count for each?":"select m.classification,  count( m.title) as artifacts_counts, avg(me.mediacount) as average_mediacount from artifact_metadata m join artifact_media me on m.id = me.objectid group by m.classification"
}
    
st.subheader("Query & Visualization")
selected_query = st.selectbox("Choose a query to run", list(query_options.keys()))

if st.button("Run Query"):
    conn = mysql.connector.connect(host="localhost", user="root", password="S23a1995!", database="harvards")
    cursor = conn.cursor()
    cursor.execute(query_options[selected_query])
    rows = cursor.fetchall()
    st.dataframe(rows)
    cursor.close()
    conn.close()

