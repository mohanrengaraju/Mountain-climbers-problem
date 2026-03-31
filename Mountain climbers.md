# Mountain Race Optimizer Solution

## Problem Analysis

We need to find the hiker with the highest effective climb rate, considering fatigue that reduces climbing speed every 100 meters of elevation gain.

## JavaScript Solution

function findBestHiker(hikers) {
    let bestScore = -1;
    let bestHikerIndex = 0;
    
    for (let hikerIndex = 0; hikerIndex < hikers.length; hikerIndex++) {
        const hiker = hikers[hikerIndex];
        const maxClimbRate = getMaxEffectiveClimbRate(hiker);
        
        if (maxClimbRate > bestScore) {
            bestScore = maxClimbRate;
            bestHikerIndex = hikerIndex;
        }
    }
    
    return bestHikerIndex;
}

function getMaxEffectiveClimbRate(checkpoints) {
    let maxRate = 0;
    
    // Find all climb segments
    let i = 0;
    while (i < checkpoints.length) {
        // Find start of climb segment
        let climbStart = i;
        
        // Find end of climb segment (maximal contiguous increasing elevation)
        let climbEnd = i;
        while (climbEnd + 1 < checkpoints.length && 
               checkpoints[climbEnd + 1][1] > checkpoints[climbEnd][1]) {
            climbEnd++;
        }
        
        // Calculate effective climb rate if we have a climb
        if (climbEnd > climbStart) {
            const elevationGain = checkpoints[climbEnd][1] - checkpoints[climbStart][1];
            const actualTime = checkpoints[climbEnd][0] - checkpoints[climbStart][0];
            
            const effectiveTime = calculateEffectiveTime(elevationGain, actualTime);
            const effectiveRate = elevationGain / effectiveTime;
            
            maxRate = Math.max(maxRate, effectiveRate);
        }
        
        // Move to next potential segment
        i = climbEnd + 1;
    }
    
    return maxRate;
}

function calculateEffectiveTime(elevationGain, actualTime) {
    // Calculate the effective time considering fatigue
    let remainingElevation = elevationGain;
    let effectiveTime = 0;
    let tierIndex = 0;
    
    while (remainingElevation > 0) {
        // Fatigue multiplier: 0.9^tierIndex
        const fatigueMultiplier = Math.pow(0.9, tierIndex);
        
        // Elevation covered in this tier (max 100m)
        const tierElevation = Math.min(100, remainingElevation);
        
        // Proportion of total climb this tier represents
        const tierProportion = tierElevation / elevationGain;
        
        // Time that would be spent in this tier at original speed
        const tierTimeAtOriginalSpeed = actualTime * tierProportion;
        
        // Effective time for this tier (adjusted for fatigue)
        effectiveTime += tierTimeAtOriginalSpeed / fatigueMultiplier;
        
        remainingElevation -= tierElevation;
        tierIndex++;
    }
    
    return effectiveTime;
}


## Test Cases

### Basic Test Case (Given Example)


function runBasicTest() {
    const hikers = [
        [(0, 0), (10, 120), (30, 240), (40, 200), (60, 350)],
        [(0, 0), (20, 200), (40, 300), (60, 310)],
        [(0, 0), (10, 90), (20, 180), (30, 270), (40, 200), (50, 330)]
    ];
    
    console.log("Basic Test Result:", findBestHiker(hikers));
    
    // Detailed analysis for verification
    hikers.forEach((hiker, index) => {
        console.log(`Hiker ${index} max effective climb rate:`, 
                    getMaxEffectiveClimbRate(hiker).toFixed(2));
    });
}


### Synthetic Data Generator

function generateSyntheticData(numHikers, maxCheckpoints) {
    const hikers = [];
    
    for (let i = 0; i < numHikers; i++) {
        const numCheckpoints = Math.floor(Math.random() * maxCheckpoints) + 2;
        const hiker = [];
        
        let currentTime = 0;
        let currentHeight = Math.floor(Math.random() * 100);
        
        hiker.push([currentTime, currentHeight]);
        
        for (let j = 1; j < numCheckpoints; j++) {
            currentTime += Math.floor(Math.random() * 30) + 1;
            
            // Mix of climbs and descents
            const isClimb = Math.random() > 0.3;
            if (isClimb) {
                currentHeight += Math.floor(Math.random() * 150) + 10;
            } else {
                currentHeight = Math.max(0, currentHeight - Math.floor(Math.random() * 50));
            }
            
            hiker.push([currentTime, currentHeight]);
        }
        
        hikers.push(hiker);
    }
    
    return hikers;
}

### Comprehensive Test Suite
function runComprehensiveTests() {
    console.log("=== Mountain Race Optimizer Test Suite ===\n");
    
    // Test 1: Edge case - single checkpoint
    console.log("Test 1: Single checkpoint per hiker");
    const test1 = [
        [[0, 100]],
        [[0, 200]]
    ];
    console.log("Result:", findBestHiker(test1), "\n");
    
    // Test 2: No climbs (all descents)
    console.log("Test 2: No climbs");
    const test2 = [
        [[0, 100], [10, 90], [20, 80]],
        [[0, 100], [10, 90], [20, 80]]
    ];
    console.log("Result:", findBestHiker(test2), "\n");
    
    // Test 3: Large fatigue test
    console.log("Test 3: Large climb with significant fatigue");
    const test3 = [
        [[0, 0], [100, 500]],  // 500m climb
        [[0, 0], [50, 150]]     // 150m climb
    ];
    console.log("Result:", findBestHiker(test3));
    console.log("Hiker 0 rate:", getMaxEffectiveClimbRate(test3[0]).toFixed(2));
    console.log("Hiker 1 rate:", getMaxEffectiveClimbRate(test3[1]).toFixed(2), "\n");
    
    // Test 4: Multiple climb segments
    console.log("Test 4: Multiple climb segments");
    const test4 = [
        [[0, 0], [10, 50], [20, 30], [30, 100], [40, 80], [50, 200]],
        [[0, 0], [20, 180], [40, 190]]
    ];
    console.log("Result:", findBestHiker(test4), "\n");
    
    // Test 5: Large scale test
    console.log("Test 5: Large scale synthetic data");
    const largeTest = generateSyntheticData(1000, 50);
    const startTime = Date.now();
    const result = findBestHiker(largeTest);
    const endTime = Date.now();
    console.log(`Result: Hiker ${result}`);
    console.log(`Processing time: ${endTime - startTime}ms\n`);
    
    // Test 6: Performance stress test
    console.log("Test 6: Performance stress test (10,000 hikers)");
    const stressTest = generateSyntheticData(10000, 20);
    const stressStart = Date.now();
    const stressResult = findBestHiker(stressTest);
    const stressEnd = Date.now();
    console.log(`Result: Hiker ${stressResult}`);
    console.log(`Processing time: ${stressEnd - stressStart}ms`);
}

// Run all tests
runBasicTest();
console.log("\n" + "=".repeat(50) + "\n");
runComprehensiveTests();


## Complexity Analysis

- **Time Complexity**: O(N × M) where N is the number of hikers and M is the average number of checkpoints per hiker
- **Space Complexity**: O(1) additional space (not counting input)

## Key Implementation Details

1. **Climb Segment Detection**: Identifies maximal contiguous subsequences where elevation strictly increases
2. **Fatigue Calculation**: Properly applies cumulative 0.9× multiplier for each 100m tier
3. **Effective Time Formula**: Adjusts actual time based on the proportion of climb in each fatigue tier
4. **Edge Cases Handled**:
   - Single checkpoint hikers
   - No climb segments
   - Very large climbs with many fatigue tiers
   - Multiple climb segments per hiker

## Optimization Notes

The solution is already optimal for the given constraints:
- Linear scan through each hiker's checkpoints
- No redundant calculations
- Efficient fatigue computation using mathematical formula
- Handles up to 200,000 total checkpoints efficiently
