Welcome to the yachts wiki!<br>
It`s my first student django project. Site created for some Yacht club, in this project I've used PostgreSQL 9.5.<br>
This site provides you with opportunities such as:
- Register and login as owner or renter;

- Yachts viewing;

- Filter by criteria;
- Rent yacht, if you logged as renter;

- Add yacht, then hire crew for yacht, if you logged as owner;

- Order a yacht repair, if you logged as owner;

- View statistics, if you logged as owner;
<br>
Incomes and expenses in statistics of yacht, calculating in the DB function and it also has a few tgiggers, code below:

-----------------------------------------------------------------
Function to calculate incomes and expenses of yacht
-----------------------------------------------------------------
CREATE OR REPLACE FUNCTION maintance_month (bid INT)<br>
RETURNS<br>
TABLE (id integer,month_count integer, all_time_count integer, month_sum bigint, all_time_sum bigint,
	crew_count integer, total_salary bigint, repair_exp bigint)<br>
AS $$<br>
DECLARE <br>
month_count integer;
all_time_count integer;
month_sum bigint;
all_time_sum bigint;
crew_count integer;
total_salary bigint;
repair_exp bigint;<br>
BEGIN<br>
select count(boat_id) into month_count from boats_rentcontract
where boat_id=bid AND date_trunc('month', date_end) = date_trunc('month',now());<br>
select count(boat_id) into all_time_count from 
boats_rentcontract where boat_id=bid;<br>
select sum(total_price) into month_sum from boats_rentcontract 
where boat_id=bid AND date_trunc('month', date_end) = date_trunc('month',now());<br>
select sum(total_price) into all_time_sum from
boats_rentcontract where boat_id=bid;<br>
select count(crew_id) into crew_count from boats_boatcrew where 
boat_id=bid;<br>
select sum((extract(days from (date_trunc('day',now()) – 
date_trunc('day', date_take_post)))/30)*salary) into total_salary from boats_boatcrew where boat_id=bid;<br>
select sum(repair_price) into repair_exp from 
boats_repaircontract where boat_id=bid;<br>
return Query<br>
select 1 as id, month_count, all_time_count, month_sum, all_time_sum, crew_count, total_salary, repair_exp;<br>
END;<br>
$$ LANGUAGE plpgsql;

-----------------------------------------------------------------
Trigger function to perform the INSERT operation to a table "boats_boat" that checks the dates of a new contract with existing rental contracts and repairs, and whether there is a yacht Captain
-----------------------------------------------------------------
CREATE OR REPLACE FUNCTION check_overlaps_F() RETURNS TRIGGER<br>
AS $$<br>
DECLARE<br>
r_beg boats_rentcontract.date_begin%TYPE;
r_end boats_rentcontract.date_end%TYPE;
b_beg boats_repaircontract.date_begin%TYPE;
b_end boats_repaircontract.date_end%TYPE;
cap boats_boatcrew.post%TYPE;
overlap BOOLEAN;<br>
BEGIN<br>
SELECT date_begin into r_beg FROM boats_rentcontract where boats_rentcontract.boat_id = New.boat_id;<br>
SELECT date_end into r_end FROM boats_rentcontract where boats_rentcontract.boat_id = New.boat_id;<br>
SELECT date_begin into b_beg FROM boats_repaircontract where boats_repaircontract.boat_id = New.boat_id;<br>
SELECT date_end into b_end FROM boats_repaircontract where boats_repaircontract.boat_id = New.boat_id;<br>
SELECT post into cap FROM boats_boatcrew where boats_boatcrew.boat_id = New.boat_id and boats_boatcrew.post='Captain';<br>
IF cap IS NULL THEN<br>
	RAISE EXCEPTION 'Boat not available, there is no Captain';<br>
end if;<br>
overlap := False;<br>
FOR r_beg, r_end in SELECT date_begin, date_end FROM boats_rentcontract where boats_rentcontract.boat_id = New.boat_id<br>
	LOOP IF (NEW.date_begin = r_end OR NEW.date_end = r_beg) THEN overlap := False;<br>
	ELSIF ((NEW.date_begin >=  r_beg AND NEW.date_begin <= r_end) OR (NEW.date_end >=  r_beg AND  NEW.date_end <= r_end)) THEN overlap := True;<br>
	ELSIF (NEW.date_begin <= r_beg AND NEW.date_begin >= r_end) THEN overlap := True;<br>
	END IF;<br>
END LOOP;<br>
IF overlap = True Then<br>
	RAISE EXCEPTION 'Overlap';<br>
END IF;<br>
FOR b_beg, b_end in SELECT date_begin, date_end FROM boats_repaircontract where boats_repaircontract.boat_id = New.boat_id<br>
	LOOP IF (NEW.date_begin = b_end OR NEW.date_end  = b_beg) THEN overlap := False;<br>
	ELSIF ((NEW.date_begin >=  b_beg AND NEW.date_begin <= b_end) OR (NEW.date_end >= b_beg AND  NEW.date_end <= b_end)) THEN overlap := True;<br>
	ELSIF (NEW.date_begin <= b_beg AND NEW.date_end >= b_end) THEN overlap := True;<br>
	END IF;<br>
END LOOP;<br>
IF overlap = True Then<br>
	RAISE EXCEPTION 'Overlap';<br>
ELSE RETURN NEW;<br>
END IF;<br>
END;<br>
$$ LANGUAGE plpgSQL;<br>
CREATE TRIGGER check_overlaps<br>
BEFORE INSERT ON boats_rentcontract<br>
FOR EACH ROW EXECUTE PROCEDURE check_overlaps_F();

-----------------------------------------------------------------
Trigger function for the INSERT operation to a table "boats_boatcrew" that verifies whether the selected crew member has been recruited and whether the captain is on the yacht
-----------------------------------------------------------------
CREATE OR REPLACE FUNCTION crewrecruit_F() RETURNS TRIGGER<br>
AS $$<br>
DECLARE<br>
recr boats_crew.recruited%TYPE;
cap boats_boatcrew.post%TYPE;<br>
BEGIN<br>
select recruited into recr from boats_crew where id = NEW.crew_id;<br>
select post into cap from boats_boatcrew where boat_id = NEW.boat_id AND post='Captain';<br>
IF (recr = TRUE ) THEN <br>
	RAISE EXCEPTION 'This man already recruited';<br>
ELSIF (cap is not null and NEW.post ='Captain') THEN<br>
	RAISE EXCEPTION 'This yacht already have captain';<br>
ELSE<br>
	UPDATE boats_crew SET recruited = TRUE WHERE id = NEW.crew_id;<br>
RETURN NEW;<br>
END IF;<br>
END;<br>
$$ LANGUAGE plpgSQL;<br>
CREATE TRIGGER crewrecruit<br>
BEFORE INSERT ON boats_boatcrew<br>
FOR EACH ROW EXECUTE PROCEDURE crewrecruit_F();

-----------------------------------------------------------------
Trigger function for the UPDATE operation to the "boats_boatcrew" table that checks whether the selected crew member is recruited and whether the captain is on the yacht
-----------------------------------------------------------------
CREATE OR REPLACE FUNCTION crewcap_F() RETURNS TRIGGER<br>
AS $$<br>
DECLARE<br>
cap boats_boatcrew.post%TYPE;<br>
BEGIN<br>
select post into cap from boats_boatcrew where boat_id = NEW.boat_id AND post='Captain';<br>
IF (cap is not null and NEW.post ='Captain') THEN <br>
	RAISE EXCEPTION 'This yacht already have captain';<br>
ELSE RETURN NEW;<br>
END IF;<br>
END;<br>
$$ LANGUAGE plpgSQL;<br>
CREATE TRIGGER crewcap<br>
BEFORE UPDATE ON boats_boatcrew<br>
FOR EACH ROW EXECUTE PROCEDURE crewcap_F();<br>

-----------------------------------------------------------------
Trigger function for the INSERT operation to the "boats_repaircontract" table, which checks the dates of a new repair contract with existing lease and repair contracts
-----------------------------------------------------------------
CREATE OR REPLACE FUNCTION check_overlaps_repair_F() RETURNS TRIGGER<br>
AS $$<br>
DECLARE<br>
r_beg boats_rentcontract.date_begin%TYPE;
r_end boats_rentcontract.date_end%TYPE;
b_beg boats_repaircontract.date_begin%TYPE;
b_end boats_repaircontract.date_end%TYPE;
overlap BOOLEAN;<br>
BEGIN<br>
overlap := False;<br>
FOR r_beg, r_end in SELECT date_begin, date_end FROM boats_rentcontract where boats_rentcontract.boat_id = New.boat_id
	LOOP IF (NEW.date_begin = r_end OR NEW.date_end = r_beg) THEN overlap := False;<br>
	ELSIF ((NEW.date_begin >=  r_beg AND NEW.date_begin <= r_end) OR (NEW.date_end >=  r_beg AND  NEW.date_end <= r_end)) THEN<br>
		overlap := True;<br>
	ELSIF (NEW.date_begin <= r_beg AND NEW.date_begin >= r_end) THEN overlap := True;<br>
	END IF;<br>
END LOOP;<br>
IF overlap = True Then<br>
	RAISE EXCEPTION 'Overlap';<br>
END IF;<br>
FOR b_beg, b_end in SELECT date_begin, date_end FROM boats_repaircontract where boats_repaircontract.boat_id = New.boat_id<br>
	LOOP IF (NEW.date_begin = b_end OR NEW.date_end  = b_beg) THEN overlap := False;<br>
	ELSIF ((NEW.date_begin >=  b_beg AND NEW.date_begin <= b_end) OR (NEW.date_end >= b_beg AND  NEW.date_end <= b_end)) THEN overlap := True;<br>
	ELSIF (NEW.date_begin <= b_beg AND NEW.date_end >= b_end) THEN overlap := True;<br>
	END IF;<br>
END LOOP;<br>
IF overlap = True Then<br>
	RAISE EXCEPTION 'Overlap';<br>
ELSE RETURN NEW;<br>
END IF;<br>
END;<br>
$$ LANGUAGE plpgSQL;<br>
CREATE TRIGGER check_overlaps_repair<br>
BEFORE INSERT ON boats_repaircontract<br>
FOR EACH ROW EXECUTE PROCEDURE check_overlaps_repair_F();