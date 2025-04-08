
ALTER FUNCTION [vrr].[InterpolatePVTCompletion]
(
	@pressure float, 
	@completion varchar(32),
    @effective_date date
)

RETURNS 
@RoundedInterpolatedValues TABLE
(
    pressure float,
    OIL_FORMATION_VOLUME_FACTOR float,
    GAS_FORMATION_VOLUME_FACTOR float,
    WATER_FORMATION_VOLUME_FACTOR float,
    SOLUTION_GAS_OIL_RATIO float,
    VOLATIZED_OIL_GAS_RATIO float,
    VISCOSITY_OIL float,
    VISCOSITY_WATER float,
    VISCOSITY_GAS float,
    INJECTED_GAS_FORMATION_VOLUME_FACTOR float,
    INJECTED_WATER_FORMATION_VOLUME_FACTOR float
)
AS
BEGIN
	-- Fill the table variable with the rows for your result set
	DECLARE @Lowerbound TABLE (
    	PRESSURE float,
    	OIL_FORMATION_VOLUME_FACTOR float,
    	GAS_FORMATION_VOLUME_FACTOR float,
    	WATER_FORMATION_VOLUME_FACTOR float,
    	SOLUTION_GAS_OIL_RATIO float,
    	VOLATIZED_OIL_GAS_RATIO float,
    	VISCOSITY_OIL float,
    	VISCOSITY_WATER float,
    	VISCOSITY_GAS float,
    	INJECTED_GAS_FORMATION_VOLUME_FACTOR float,
    	INJECTED_WATER_FORMATION_VOLUME_FACTOR float
    	)
	DECLARE @Upperbound TABLE (
    	PRESSURE float,
    	OIL_FORMATION_VOLUME_FACTOR float,
    	GAS_FORMATION_VOLUME_FACTOR float,
    	WATER_FORMATION_VOLUME_FACTOR float,
    	SOLUTION_GAS_OIL_RATIO float,
    	VOLATIZED_OIL_GAS_RATIO float,
    	VISCOSITY_OIL float,
    	VISCOSITY_WATER float,
    	VISCOSITY_GAS float,
    	INJECTED_GAS_FORMATION_VOLUME_FACTOR float,
    	INJECTED_WATER_FORMATION_VOLUME_FACTOR float
	)
	DECLARE @SecondBound TABLE (
    	PRESSURE float,
    	OIL_FORMATION_VOLUME_FACTOR float,
    	GAS_FORMATION_VOLUME_FACTOR float,
    	WATER_FORMATION_VOLUME_FACTOR float,
    	SOLUTION_GAS_OIL_RATIO float,
    	VOLATIZED_OIL_GAS_RATIO float,
    	VISCOSITY_OIL float,
    	VISCOSITY_WATER float,
    	VISCOSITY_GAS float,
    	INJECTED_GAS_FORMATION_VOLUME_FACTOR float,
    	INJECTED_WATER_FORMATION_VOLUME_FACTOR float
	)
	DECLARE @interpolatedValues TABLE
	(
    	PRESSURE float,
    	OIL_FORMATION_VOLUME_FACTOR float,
    	GAS_FORMATION_VOLUME_FACTOR float,
    	WATER_FORMATION_VOLUME_FACTOR float,
    	SOLUTION_GAS_OIL_RATIO float,
    	VOLATIZED_OIL_GAS_RATIO float,
    	VISCOSITY_OIL float,
    	VISCOSITY_WATER float,
    	VISCOSITY_GAS float,
    	INJECTED_GAS_FORMATION_VOLUME_FACTOR float,
    	INJECTED_WATER_FORMATION_VOLUME_FACTOR float
	)
	DECLARE @PVTWithEndDate TABLE 
	(
    	ID_COMPLETION varchar(32),
    	TEST_DATE date,
    	END_DATE date,
    	pressure float,
    	OIL_FORMATION_VOLUME_FACTOR float,
    	GAS_FORMATION_VOLUME_FACTOR float,
    	WATER_FORMATION_VOLUME_FACTOR float,
    	SOLUTION_GAS_OIL_RATIO float,
    	VOLATIZED_OIL_GAS_RATIO float,
    	VISCOSITY_OIL float,
    	VISCOSITY_WATER float,
    	VISCOSITY_GAS float,
    	INJECTED_GAS_FORMATION_VOLUME_FACTOR float,
    	INJECTED_WATER_FORMATION_VOLUME_FACTOR float
	)

INSERT INTO @PVTWithEndDate (ID_COMPLETION, TEST_DATE, PRESSURE, OIL_FORMATION_VOLUME_FACTOR,
							GAS_FORMATION_VOLUME_FACTOR, WATER_FORMATION_VOLUME_FACTOR, 
							SOLUTION_GAS_OIL_RATIO, VOLATIZED_OIL_GAS_RATIO, VISCOSITY_OIL, VISCOSITY_WATER, 
							VISCOSITY_GAS, INJECTED_GAS_FORMATION_VOLUME_FACTOR, INJECTED_WATER_FORMATION_VOLUME_FACTOR, END_DATE)
SELECT 	ID_COMPLETION, TEST_DATE, PRESSURE, OIL_FORMATION_VOLUME_FACTOR,
		GAS_FORMATION_VOLUME_FACTOR, WATER_FORMATION_VOLUME_FACTOR, 
		SOLUTION_GAS_OIL_RATIO, VOLATIZED_OIL_GAS_RATIO, VISCOSITY_OIL, VISCOSITY_WATER, 
		VISCOSITY_GAS, INJECTED_GAS_FORMATION_VOLUME_FACTOR, INJECTED_WATER_FORMATION_VOLUME_FACTOR,
		COALESCE((SELECT min(TEST_DATE) from vrr.COMPLETION_PVT_CHARACTERISTICS cpvt where cpvt.TEST_DATE != vrr.COMPLETION_PVT_CHARACTERISTICS.TEST_DATE and cpvt.TEST_DATE > vrr.COMPLETION_PVT_CHARACTERISTICS.TEST_DATE and cpvt.ID_COMPLETION = vrr.COMPLETION_PVT_CHARACTERISTICS.ID_COMPLETION),'9999-12-31 00:00:00.0000000' ) as END_DATE
FROM vrr.COMPLETION_PVT_CHARACTERISTICS


INSERT INTO @Lowerbound (PRESSURE, OIL_FORMATION_VOLUME_FACTOR, GAS_FORMATION_VOLUME_FACTOR, WATER_FORMATION_VOLUME_FACTOR, 
				SOLUTION_GAS_OIL_RATIO, VOLATIZED_OIL_GAS_RATIO, VISCOSITY_OIL, VISCOSITY_WATER, 
				VISCOSITY_GAS, INJECTED_GAS_FORMATION_VOLUME_FACTOR,INJECTED_WATER_FORMATION_VOLUME_FACTOR)
SELECT
PRESSURE, OIL_FORMATION_VOLUME_FACTOR, GAS_FORMATION_VOLUME_FACTOR, WATER_FORMATION_VOLUME_FACTOR, SOLUTION_GAS_OIL_RATIO,
VOLATIZED_OIL_GAS_RATIO, VISCOSITY_OIL, VISCOSITY_WATER, VISCOSITY_GAS, INJECTED_GAS_FORMATION_VOLUME_FACTOR,INJECTED_WATER_FORMATION_VOLUME_FACTOR
FROM @PVTWithEndDate
Where PRESSURE = (select max(pressure) from @PVTWithEndDate p where p.pressure < @pressure and p.ID_COMPLETION = @completion
                    and @effective_date >= p.TEST_DATE and @effective_date < p.END_DATE)
and ID_COMPLETION = @completion
and @effective_date >= TEST_DATE 
and @effective_date < END_DATE


INSERT INTO @Upperbound(PRESSURE, OIL_FORMATION_VOLUME_FACTOR, GAS_FORMATION_VOLUME_FACTOR, WATER_FORMATION_VOLUME_FACTOR, 
				SOLUTION_GAS_OIL_RATIO, VOLATIZED_OIL_GAS_RATIO, VISCOSITY_OIL, VISCOSITY_WATER, 
				VISCOSITY_GAS, INJECTED_GAS_FORMATION_VOLUME_FACTOR,INJECTED_WATER_FORMATION_VOLUME_FACTOR)
SELECT
PRESSURE, OIL_FORMATION_VOLUME_FACTOR, GAS_FORMATION_VOLUME_FACTOR, WATER_FORMATION_VOLUME_FACTOR, SOLUTION_GAS_OIL_RATIO,
VOLATIZED_OIL_GAS_RATIO, VISCOSITY_OIL, VISCOSITY_WATER, VISCOSITY_GAS, INJECTED_GAS_FORMATION_VOLUME_FACTOR,INJECTED_WATER_FORMATION_VOLUME_FACTOR
FROM @PVTWithEndDate
Where PRESSURE = (select min(pressure) from @PVTWithEndDate p where p.pressure > @pressure and p.ID_COMPLETION = @completion 
                    and @effective_date >= p.TEST_DATE and @effective_date < p.END_DATE)
and ID_COMPLETION = @completion
and @effective_date >= TEST_DATE 
and @effective_date < END_DATE

--Insert interpolated values if there is an exact match
IF ((SELECT count(*) FROM @PVTWithEndDate WHERE PRESSURE = @pressure and ID_COMPLETION = @completion 
    and @effective_date >= TEST_DATE and @effective_date < END_DATE) = 1) 
BEGIN
INSERT INTO @interpolatedValues
SELECT
PRESSURE, OIL_FORMATION_VOLUME_FACTOR, GAS_FORMATION_VOLUME_FACTOR, WATER_FORMATION_VOLUME_FACTOR, SOLUTION_GAS_OIL_RATIO,
VOLATIZED_OIL_GAS_RATIO, VISCOSITY_OIL, VISCOSITY_WATER, VISCOSITY_GAS, INJECTED_GAS_FORMATION_VOLUME_FACTOR, INJECTED_WATER_FORMATION_VOLUME_FACTOR
FROM @PVTWithEndDate 
Where PRESSURE = @pressure
and ID_COMPLETION = @completion
and @effective_date >= TEST_DATE
and @effective_date < END_DATE
END

--run this if no exact match and if there is a test date greater than effective date - added 1-17-2024
IF ((SELECT count(*) FROM @PVTWithEndDate WHERE PRESSURE = @pressure and ID_COMPLETION = @completion 
    and @effective_date < TEST_DATE and @effective_date < END_DATE) = 1)
BEGIN
INSERT INTO @interpolatedValues
SELECT
PRESSURE, OIL_FORMATION_VOLUME_FACTOR, GAS_FORMATION_VOLUME_FACTOR, WATER_FORMATION_VOLUME_FACTOR, SOLUTION_GAS_OIL_RATIO,
VOLATIZED_OIL_GAS_RATIO, VISCOSITY_OIL, VISCOSITY_WATER, VISCOSITY_GAS, INJECTED_GAS_FORMATION_VOLUME_FACTOR, INJECTED_WATER_FORMATION_VOLUME_FACTOR
FROM @PVTWithEndDate 
Where PRESSURE = @pressure
and ID_COMPLETION = @completion
and @effective_date < TEST_DATE
and @effective_date < END_DATE
END

--No active values of the given completion
IF (
	(SELECT count(*) FROM @PVTWithEndDate WHERE ID_COMPLETION = @completion and @effective_date >= TEST_DATE and @effective_date < END_DATE) = 0
	and
	(SELECT count(*) FROM @PVTWithEndDate WHERE ID_COMPLETION = @completion and @effective_date < TEST_DATE and @effective_date < END_DATE) = 0
	)
BEGIN
INSERT INTO @interpolatedValues
SELECT
@pressure,NULL,NULL,NULL,NULL,NULL,NULL,NULL,NULL,NULL,NULL
END

--Insert extrapolated values if there is no upper bound
IF ( (SELECT COUNT(*) FROM @Lowerbound) != 0 and (SELECT COUNT(*) FROM @Upperbound) = 0 and ((SELECT count(*) FROM @PVTWithEndDate WHERE ID_COMPLETION = @completion 
    and @effective_date >= TEST_DATE and @effective_date < END_DATE) != 0) and (SELECT count(*) FROM @PVTWithEndDate WHERE PRESSURE = @pressure and ID_COMPLETION = @completion 
    and @effective_date >= TEST_DATE and @effective_date < END_DATE) != 1)
BEGIN
INSERT INTO @SecondBound (PRESSURE, OIL_FORMATION_VOLUME_FACTOR, GAS_FORMATION_VOLUME_FACTOR, WATER_FORMATION_VOLUME_FACTOR, 
				SOLUTION_GAS_OIL_RATIO, VOLATIZED_OIL_GAS_RATIO, VISCOSITY_OIL, VISCOSITY_WATER, 
				VISCOSITY_GAS, INJECTED_GAS_FORMATION_VOLUME_FACTOR,INJECTED_WATER_FORMATION_VOLUME_FACTOR)
SELECT
PRESSURE, OIL_FORMATION_VOLUME_FACTOR, GAS_FORMATION_VOLUME_FACTOR, WATER_FORMATION_VOLUME_FACTOR, SOLUTION_GAS_OIL_RATIO,
VOLATIZED_OIL_GAS_RATIO, VISCOSITY_OIL, VISCOSITY_WATER, VISCOSITY_GAS, INJECTED_GAS_FORMATION_VOLUME_FACTOR,INJECTED_WATER_FORMATION_VOLUME_FACTOR
FROM @PVTWithEndDate pvt
Where PRESSURE = (select max(pressure) from @PVTWithEndDate p where p.pressure < (SELECT PRESSURE FROM @Lowerbound) and p.ID_COMPLETION = @completion
                    and @effective_date >= p.TEST_DATE and @effective_date < p.END_DATE)
and ID_COMPLETION = @completion
and @effective_date >= pvt.TEST_DATE -- added 2-19-25 
and @effective_date < pvt.END_DATE -- added 2-19-25 - Need to add these 2 checks to make sure we have maximum 1 row returned by the above select query. Review docs for more details. - HT


INSERT INTO @interpolatedValues
SELECT
@pressure,
vrr.Extrapolate
(   @pressure,
	(SELECT PRESSURE from @Lowerbound),
	(SELECT PRESSURE from @SecondBound),
	(SELECT OIL_FORMATION_VOLUME_FACTOR from @Lowerbound),
	(SELECT OIL_FORMATION_VOLUME_FACTOR from @SecondBound)
),
vrr.Extrapolate
(   @pressure,
	(SELECT PRESSURE from @Lowerbound),
	(SELECT PRESSURE from @SecondBound),
	(SELECT GAS_FORMATION_VOLUME_FACTOR from @Lowerbound),
	(SELECT GAS_FORMATION_VOLUME_FACTOR from @SecondBound)
),
vrr.Extrapolate
(   @pressure,
	(SELECT PRESSURE from @Lowerbound),
	(SELECT PRESSURE from @SecondBound),
	(SELECT WATER_FORMATION_VOLUME_FACTOR from @Lowerbound),
	(SELECT WATER_FORMATION_VOLUME_FACTOR from @SecondBound)
),
vrr.Extrapolate
(   @pressure,
	(SELECT PRESSURE from @Lowerbound),
	(SELECT PRESSURE from @SecondBound),
	(SELECT SOLUTION_GAS_OIL_RATIO from @Lowerbound),
	(SELECT SOLUTION_GAS_OIL_RATIO from @SecondBound)
),
vrr.Extrapolate
(   @pressure,
	(SELECT PRESSURE from @Lowerbound),
	(SELECT PRESSURE from @SecondBound),
	(SELECT VOLATIZED_OIL_GAS_RATIO from @Lowerbound),
	(SELECT VOLATIZED_OIL_GAS_RATIO from @SecondBound)
),
vrr.Extrapolate
(   @pressure,
	(SELECT PRESSURE from @Lowerbound),
	(SELECT PRESSURE from @SecondBound),
	(SELECT VISCOSITY_OIL from @Lowerbound),
	(SELECT VISCOSITY_OIL from @SecondBound)
),
vrr.Extrapolate
(   @pressure,
	(SELECT PRESSURE from @Lowerbound),
	(SELECT PRESSURE from @SecondBound),
	(SELECT VISCOSITY_WATER from @Lowerbound),
	(SELECT VISCOSITY_WATER from @SecondBound)
),
vrr.Extrapolate
(   @pressure,
	(SELECT PRESSURE from @Lowerbound),
	(SELECT PRESSURE from @SecondBound),
	(SELECT VISCOSITY_GAS from @Lowerbound),
	(SELECT VISCOSITY_GAS from @SecondBound)
),
vrr.Extrapolate
(   @pressure,
	(SELECT PRESSURE from @Lowerbound),
	(SELECT PRESSURE from @SecondBound),
	(SELECT INJECTED_GAS_FORMATION_VOLUME_FACTOR from @Lowerbound),
	(SELECT INJECTED_GAS_FORMATION_VOLUME_FACTOR from @SecondBound)
),
vrr.Extrapolate
(   @pressure,
	(SELECT PRESSURE from @Lowerbound),
	(SELECT PRESSURE from @SecondBound),
	(SELECT INJECTED_WATER_FORMATION_VOLUME_FACTOR from @Lowerbound),
	(SELECT INJECTED_WATER_FORMATION_VOLUME_FACTOR from @SecondBound)
)
END

--Insert extrapolated values if there is no lower bound
IF ((SELECT COUNT(*) FROM @Upperbound) != 0 and (SELECT COUNT(*) FROM @Lowerbound) = 0 and ((SELECT count(*) FROM @PVTWithEndDate WHERE ID_COMPLETION = @completion 
    and @effective_date >= TEST_DATE and @effective_date < END_DATE) != 0) and (SELECT count(*) FROM @PVTWithEndDate WHERE PRESSURE = @pressure and ID_COMPLETION = @completion 
    and @effective_date >= TEST_DATE and @effective_date < END_DATE) != 1)
BEGIN
INSERT INTO @SecondBound (PRESSURE, OIL_FORMATION_VOLUME_FACTOR, GAS_FORMATION_VOLUME_FACTOR, WATER_FORMATION_VOLUME_FACTOR, 
				SOLUTION_GAS_OIL_RATIO, VOLATIZED_OIL_GAS_RATIO, VISCOSITY_OIL, VISCOSITY_WATER, 
				VISCOSITY_GAS, INJECTED_GAS_FORMATION_VOLUME_FACTOR, INJECTED_WATER_FORMATION_VOLUME_FACTOR)
SELECT
PRESSURE, OIL_FORMATION_VOLUME_FACTOR, GAS_FORMATION_VOLUME_FACTOR, WATER_FORMATION_VOLUME_FACTOR, SOLUTION_GAS_OIL_RATIO,
VOLATIZED_OIL_GAS_RATIO, VISCOSITY_OIL, VISCOSITY_WATER, VISCOSITY_GAS, INJECTED_GAS_FORMATION_VOLUME_FACTOR,INJECTED_WATER_FORMATION_VOLUME_FACTOR
FROM @PVTWithEndDate 
Where PRESSURE = (select min(pressure) from @PVTWithEndDate p where p.pressure > (SELECT PRESSURE FROM @Upperbound) and p.ID_COMPLETION = @completion
                  and @effective_date >= p.TEST_DATE and @effective_date < p.END_DATE)
and ID_COMPLETION = @completion



INSERT INTO @interpolatedValues
SELECT
@pressure,
vrr.Extrapolate
(   @pressure,
	(SELECT PRESSURE from @Upperbound),
	(SELECT PRESSURE from @SecondBound),
	(SELECT OIL_FORMATION_VOLUME_FACTOR from @Upperbound),
	(SELECT OIL_FORMATION_VOLUME_FACTOR from @SecondBound)
),
vrr.Extrapolate
(   @pressure,
	(SELECT PRESSURE from @Upperbound),
	(SELECT PRESSURE from @SecondBound),
	(SELECT GAS_FORMATION_VOLUME_FACTOR from @Upperbound),
	(SELECT GAS_FORMATION_VOLUME_FACTOR from @SecondBound)
),
vrr.Extrapolate
(   @pressure,
	(SELECT PRESSURE from @Upperbound),
	(SELECT PRESSURE from @SecondBound),
	(SELECT WATER_FORMATION_VOLUME_FACTOR from @Upperbound),
	(SELECT WATER_FORMATION_VOLUME_FACTOR from @SecondBound)
),
vrr.Extrapolate
(   @pressure,
	(SELECT PRESSURE from @Upperbound),
	(SELECT PRESSURE from @SecondBound),
	(SELECT SOLUTION_GAS_OIL_RATIO from @Upperbound),
	(SELECT SOLUTION_GAS_OIL_RATIO from @SecondBound)
),
vrr.Extrapolate
(   @pressure,
	(SELECT PRESSURE from @Upperbound),
	(SELECT PRESSURE from @SecondBound),
	(SELECT VOLATIZED_OIL_GAS_RATIO from @Upperbound),
	(SELECT VOLATIZED_OIL_GAS_RATIO from @SecondBound)
),
vrr.Extrapolate
(   @pressure,
	(SELECT PRESSURE from @Upperbound),
	(SELECT PRESSURE from @SecondBound),
	(SELECT VISCOSITY_OIL from @Upperbound),
	(SELECT VISCOSITY_OIL from @SecondBound)
),
vrr.Extrapolate
(   @pressure,
	(SELECT PRESSURE from @Upperbound),
	(SELECT PRESSURE from @SecondBound),
	(SELECT VISCOSITY_WATER from @Upperbound),
	(SELECT VISCOSITY_WATER from @SecondBound)
),
vrr.Extrapolate
(   @pressure,
	(SELECT PRESSURE from @Upperbound),
	(SELECT PRESSURE from @SecondBound),
	(SELECT VISCOSITY_GAS from @Upperbound),
	(SELECT VISCOSITY_GAS from @SecondBound)
),
vrr.Extrapolate
(   @pressure,
	(SELECT PRESSURE from @Upperbound),
	(SELECT PRESSURE from @SecondBound),
	(SELECT INJECTED_GAS_FORMATION_VOLUME_FACTOR from @Upperbound),
	(SELECT INJECTED_GAS_FORMATION_VOLUME_FACTOR from @SecondBound)
),
vrr.Extrapolate
(   @pressure,
	(SELECT PRESSURE from @Upperbound),
	(SELECT PRESSURE from @SecondBound),
	(SELECT INJECTED_WATER_FORMATION_VOLUME_FACTOR from @Upperbound),
	(SELECT INJECTED_WATER_FORMATION_VOLUME_FACTOR from @SecondBound)
)
END

--Insert interpolated values if there is no exact match and there is an upper and lower bound
IF ((SELECT count(*) FROM @PVTWithEndDate WHERE PRESSURE = @pressure and @effective_date >= TEST_DATE and @effective_date < END_DATE and ID_COMPLETION = @completion) = 0 AND (SELECT COUNT(*) FROM @Lowerbound) = 1 AND (SELECT COUNT(*) FROM @Upperbound) = 1) 
BEGIN
INSERT INTO @interpolatedValues
select
@pressure,
vrr.Interpolate
(   @pressure,
	(SELECT PRESSURE from @Lowerbound),
	(SELECT PRESSURE from @Upperbound),
	(SELECT OIL_FORMATION_VOLUME_FACTOR from @Lowerbound),
	(SELECT OIL_FORMATION_VOLUME_FACTOR from @Upperbound)
),
vrr.Interpolate
(   @pressure,
	(SELECT PRESSURE from @Lowerbound),
	(SELECT PRESSURE from @Upperbound),
	(SELECT GAS_FORMATION_VOLUME_FACTOR from @Lowerbound),
	(SELECT GAS_FORMATION_VOLUME_FACTOR from @Upperbound)
),
vrr.Interpolate
(   @pressure,
	(SELECT PRESSURE from @Lowerbound),
	(SELECT PRESSURE from @Upperbound),
	(SELECT WATER_FORMATION_VOLUME_FACTOR from @Lowerbound),
	(SELECT WATER_FORMATION_VOLUME_FACTOR from @Upperbound)
),
vrr.Interpolate
(   @pressure,
	(SELECT PRESSURE from @Lowerbound),
	(SELECT PRESSURE from @Upperbound),
	(SELECT SOLUTION_GAS_OIL_RATIO from @Lowerbound),
	(SELECT SOLUTION_GAS_OIL_RATIO from @Upperbound)
),
vrr.Interpolate
(   @pressure,
	(SELECT PRESSURE from @Lowerbound),
	(SELECT PRESSURE from @Upperbound),
	(SELECT VOLATIZED_OIL_GAS_RATIO from @Lowerbound),
	(SELECT VOLATIZED_OIL_GAS_RATIO from @Upperbound)
),
vrr.Interpolate
(   @pressure,
	(SELECT PRESSURE from @Lowerbound),
	(SELECT PRESSURE from @Upperbound),
	(SELECT VISCOSITY_OIL from @Lowerbound),
	(SELECT VISCOSITY_OIL from @Upperbound)
),
vrr.Interpolate
(   @pressure,
	(SELECT PRESSURE from @Lowerbound),
	(SELECT PRESSURE from @Upperbound),
	(SELECT VISCOSITY_WATER from @Lowerbound),
	(SELECT VISCOSITY_WATER from @Upperbound)
),
vrr.Interpolate
(   @pressure,
	(SELECT PRESSURE from @Lowerbound),
	(SELECT PRESSURE from @Upperbound),
	(SELECT VISCOSITY_GAS from @Lowerbound),
	(SELECT VISCOSITY_GAS from @Upperbound)
),
vrr.Interpolate
(   @pressure,
	(SELECT PRESSURE from @Lowerbound),
	(SELECT PRESSURE from @Upperbound),
	(SELECT INJECTED_GAS_FORMATION_VOLUME_FACTOR from @Lowerbound),
	(SELECT INJECTED_GAS_FORMATION_VOLUME_FACTOR from @Upperbound)
),
vrr.Interpolate
(   @pressure,
	(SELECT PRESSURE from @Lowerbound),
	(SELECT PRESSURE from @Upperbound),
	(SELECT INJECTED_WATER_FORMATION_VOLUME_FACTOR from @Lowerbound),
	(SELECT INJECTED_WATER_FORMATION_VOLUME_FACTOR from @Upperbound)
)
END
	INSERT INTO @RoundedInterpolatedValues
	SELECT 
	ROUND(PRESSURE, 5),
	ROUND(OIL_FORMATION_VOLUME_FACTOR, 5),
	ROUND(GAS_FORMATION_VOLUME_FACTOR, 5),
	ROUND(WATER_FORMATION_VOLUME_FACTOR, 5),
	ROUND(SOLUTION_GAS_OIL_RATIO, 5),
	ROUND(VOLATIZED_OIL_GAS_RATIO, 5),
	ROUND(VISCOSITY_OIL, 5),
	ROUND(VISCOSITY_WATER, 5),
	ROUND(VISCOSITY_GAS, 5),
	ROUND(INJECTED_GAS_FORMATION_VOLUME_FACTOR, 5),
	ROUND(INJECTED_WATER_FORMATION_VOLUME_FACTOR, 5)
	FROM @interpolatedValues
	RETURN
END
